# Reference: Call queue with hold music and voicemail

The details behind this example. To set it up and run it, start with the [README](./README.md).

## How it works

Vobiz requests your Answer URL when a call arrives and executes whatever XML you
return. Every hold cycle here is one webhook round trip, so the loop is driven by
`<Redirect>` rather than by anything long-running on your server.

```
POST /answer                    CallUUID recorded, attempts = 0
  └── <Speak> "All agents are busy. Please hold."
        └── <Redirect> → /queue-hold
              │
              ├── attempts >= MAX_WAIT_CYCLES ?
              │     └── yes → <Speak> apology → <Redirect> → /queue-voicemail
              │                 └── <Record> → /voicemail-done → <Hangup>
              │                       └── callbackUrl → /voicemail-file (MP3 URL)
              │
              └── no → <Speak> agent-availability line
                        <Play loop="1"> hold audio
                        <Wait length="HOLD_WAIT_SECS"/>
                        └── <Redirect> → /queue-try-agent   (attempts += 1)
                              │
                              ├── no agent and no fallback number
                              │     └── <Redirect> → /queue-hold   (next cycle)
                              │
                              └── agent selected round-robin
                                    <Dial timeout="15" callerId="FROM_NUMBER">
                                      <Number>agent</Number>
                                    </Dial>
                                    ├── action → /dial-complete
                                    │     ├── DialStatus=completed → connected,
                                    │     │     <Speak> goodbye → <Hangup>
                                    │     └── otherwise → <Redirect> → /queue-hold
                                    └── Dial fell through → <Redirect> → /queue-hold
```

Three details are worth reading twice:

- **The counter is incremented in `/queue-try-agent`, not in `/queue-hold`.** The
  gate at the top of `/queue-hold` therefore compares *attempts already made*
  against `MAX_WAIT_CYCLES`. With the code default of `2`, a caller hears the
  greeting, one hold cycle, a first dial attempt, a second hold cycle, a second
  dial attempt, and is then offered voicemail.
- **Hold audio and hold time are separate elements.** `<Play loop="1">` plays the
  clip once; `<Wait length="HOLD_WAIT_SECS"/>` holds the leg for the full period.
  If the clip is shorter than the wait, the remainder is silence.
- **The dial result is the final `DialStatus`.** Vobiz reports `completed`,
  `busy`, `failed`, `cancel`, `timeout` or `no-answer` to the `action` URL.
  `/dial-complete` treats `completed` as a successful bridge and sends everything
  else back into hold. See
  [Dial status reporting](https://www.vobiz.ai/docs/xml/dial/dial-status-reporting).

## Architecture

| File | Responsibility |
|---|---|
| `server.py` | FastAPI app. Serves the Vobiz XML webhooks, the agent/queue JSON API and `/health`; reads configuration; opens the ngrok tunnel when `PUBLIC_URL` is unset. |
| `queue_store.py` | `QueueStore` — in-memory agent pool with round-robin dispatch (`next_agent_number`), per-call `QueueMetric` records, queue status and aggregate metrics. |
| `.env.example` | Template for the environment file. Copy to `.env`, which is git-ignored. |
| `requirements.txt` | Pinned dependencies: FastAPI, Uvicorn, python-multipart, python-dotenv, pyngrok, requests, pydantic. |
| `LICENSE` | MIT license text. |

`call_attempts` — the per-call attempt counter — lives in `server.py` as a plain
dictionary keyed by `CallUUID`. It is seeded in `/answer` and cleared on a
successful connection or on `/hangup`.

## Running it

```bash
source .venv/bin/activate
python server.py
```

You should see the startup banner:

```
============================================================
  06 — Call Queue / Hold Music
  Answer URL    : https://<tunnel>.ngrok-free.app/answer
  Add agent     : POST https://<tunnel>.ngrok-free.app/agents
  Queue status  : GET  https://<tunnel>.ngrok-free.app/queue/status
  Metrics       : GET  https://<tunnel>.ngrok-free.app/queue/metrics
  Max retries   : 2 | Hold secs: 10
============================================================
```

Exercise the JSON API:

```bash
# Register two agents — calls alternate between them
curl -X POST http://localhost:8000/agents -H 'Content-Type: application/json' \
  -d '{"number": "+15550003333", "name": "Ada"}'
curl -X POST http://localhost:8000/agents -H 'Content-Type: application/json' \
  -d '{"number": "+15550004444", "name": "Grace"}'

curl http://localhost:8000/agents
curl http://localhost:8000/queue/status
curl http://localhost:8000/queue/metrics
curl http://localhost:8000/health

# Take an agent offline
curl -X DELETE http://localhost:8000/agents/+15550003333
```

Then call your Vobiz number. The application log traces the whole path:

```
Caller joined queue — CallUUID=...
Trying agent +15550003333 — attempt=1, CallUUID=...
Agent +15550003333 did not answer — status=no-answer
Trying agent +15550004444 — attempt=2, CallUUID=...
Call connected to agent +15550004444 — CallUUID=...
Call ended — CallUUID=...
```

After the call, `GET /queue/metrics` returns the aggregate view:

```json
{
  "total_calls": 1,
  "connected": 1,
  "abandoned": 0,
  "abandonment_rate_pct": 0.0,
  "avg_wait_secs": 34.0
}
```

## Reference

### Vobiz webhooks

| Method | Path | Returns | Description |
|---|---|---|---|
| POST | `/answer` | XML | Entry point. Records the caller in the queue, zeroes the attempt counter, greets, redirects to `/queue-hold`. |
| POST | `/queue-hold` | XML | Cycle gate. Offers voicemail once attempts reach `MAX_WAIT_CYCLES`; otherwise announces availability, plays hold audio, waits, redirects to `/queue-try-agent`. |
| POST | `/queue-try-agent` | XML | Increments the attempt counter, picks the next agent round-robin and dials it with a 15-second ring timeout. |
| POST | `/dial-complete` | XML | Dial `action` URL. `DialStatus=completed` records the connection and hangs up; anything else returns the caller to hold. |
| POST | `/queue-voicemail` | XML | Records a message: `maxLength="60"`, silence `timeout="5"`, `finishOnKey="*"`, `playBeep="true"`, `fileFormat="mp3"`. |
| POST | `/voicemail-done` | XML | `Record` action URL. Thanks the caller and hangs up. |
| POST | `/voicemail-file` | `OK` | `Record` `callbackUrl`. Logs the finished recording URL. |
| POST | `/hangup` | `OK` | Hangup URL. Marks a still-waiting caller as abandoned and clears the attempt counter. |

`/answer` and `/hangup` read form fields posted by Vobiz (`CallUUID`,
`DialStatus`, `RecordingDuration`, `RecordUrl`); `call_uuid` and `agent` are
carried between hops as query-string parameters on the callback URLs this app
generates.

### Agent and queue API

| Method | Path | Body | Description |
|---|---|---|---|
| POST | `/agents` | `{"number": "+15550003333", "name": "Ada"}` | Registers an agent as available. Returns `201` with the agent record. |
| DELETE | `/agents/{number}` | — | Takes an agent offline. `404` if the number is not registered. |
| GET | `/agents` | — | Lists registered agents with `calls_handled` and `last_call_at`. |
| GET | `/queue/status` | — | `callers_waiting`, `agents_available`, and the agent list. |
| GET | `/queue/metrics` | — | `total_calls`, `connected`, `abandoned`, `abandonment_rate_pct`, `avg_wait_secs`. |
| GET | `/health` | — | Liveness check, echoing the base URL and current queue status. |

### XML elements used

| Element | Used for | Attributes set here |
|---|---|---|
| [`<Speak>`](https://www.vobiz.ai/docs/xml/speak) | Greeting, availability line, connection and sign-off prompts | `voice="WOMAN"`, `language="en-US"` |
| [`<Play>`](https://www.vobiz.ai/docs/xml/play) | Hold audio from `HOLD_MUSIC_URL` | `loop="1"` |
| [`<Wait>`](https://www.vobiz.ai/docs/xml/wait) | The hold period itself | `length="HOLD_WAIT_SECS"` |
| [`<Dial>`](https://www.vobiz.ai/docs/xml/dial) with [`<Number>`](https://www.vobiz.ai/docs/xml/dial/number) | Ringing the selected agent | `action`, `method="POST"`, `timeout="15"`, `callerId` |
| [`<Record>`](https://www.vobiz.ai/docs/xml/record) | Voicemail after the last attempt | `action`, `method="POST"`, `maxLength="60"`, `timeout="5"`, `finishOnKey="*"`, `playBeep="true"`, `fileFormat="mp3"`, `redirect="true"`, `callbackUrl` |
| [`<Redirect>`](https://www.vobiz.ai/docs/xml/redirect) | Every hop of the hold loop | `method="POST"` |
| [`<Hangup>`](https://www.vobiz.ai/docs/xml/hangup) | Ending the call after connection or voicemail | — |
