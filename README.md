# Call queue with hold music and voicemail

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-call-queue-xml-python)

Put callers in a queue with hold music while your server dials available agents in turn, and offer voicemail when nobody answers.

**Built with:** Python, VobizXML `<Speak>`, `<Play>`, `<Wait>`, `<Dial>`, `<Record>` and `<Redirect>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="Callers hear hold music while your server dials available agents in turn; if nobody answers after a set number of rounds, the caller can leave a voicemail.">
</picture>

1. A caller dials your number.
2. The phone network delivers the call to Vobiz.
3. Vobiz fetches `/answer` from your server.
4. Your server greets the caller, plays hold music for `HOLD_WAIT_SECS`, then returns a Dial for the next available agent, round robin.
5. Vobiz rings the agent. If they answer, the caller is connected. If not, the caller goes back on hold; after `MAX_WAIT_CYCLES` rounds they're offered voicemail.
6. The phone network rings the phone.

## Before you start

- Python 3.9 or newer.
- A Vobiz account with a phone number (DID).
- A phone to act as an agent.
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-Call-Queue-XML-Python.git
cd Vobiz-Call-Queue-XML-Python
```

### 2. Install the dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure

```bash
cp .env.example .env
```

Fill in `.env` with the variables under [Configuration](#configuration). Leave `PUBLIC_URL` empty to use ngrok locally.

### 4. Start the server

```bash
python server.py
```

The banner prints the server's public URL, including the **Answer URL** and **Hangup URL**.

### 5. In the Vobiz console: point your number at the server

Create a [voice application](https://console.vobiz.ai/app/voice/applications) with the printed **Answer URL** and **Hangup URL**, both `POST`, then attach your number to it.

### 6. Register an agent

```bash
curl -X POST http://localhost:8000/agents \
  -H 'Content-Type: application/json' \
  -d '{"number": "+91XXXXXXXXXX", "name": "Agent 1"}'
```

With no agents registered, the queue dials `AGENT_NUMBER`.

### 7. Test it

Call your number from another phone: you hear the greeting and hold music, then the agent's phone rings. Don't answer it, and after the last round you're offered voicemail. Check `GET /queue/metrics` for waits, connections and abandoned calls.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `FROM_NUMBER` | Yes | Empty | Your Vobiz number: the caller ID on the agent leg. |
| `AGENT_NUMBER` | No | `FROM_NUMBER` | Agent phone dialed when no agent has registered. |
| `MAX_WAIT_CYCLES` | No | `2` (`.env.example` sets `3`) | Dial rounds before the caller is offered voicemail. |
| `HOLD_WAIT_SECS` | No | `10` (`.env.example` sets `20`) | Seconds of hold each round. |
| `HOLD_MUSIC_URL` | No | A short beep | Public MP3 or OGG played each round. |
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

## Endpoints

Vobiz calls `/answer` (the **Answer URL**), `/queue-hold`, `/queue-try-agent`, `/dial-complete`, `/queue-voicemail`, `/voicemail-done`, `/voicemail-file` and `/hangup` (the **Hangup URL**). Your app uses these:

| Method | Path | Description |
|---|---|---|
| POST | `/agents` | Register an available agent: `{number, name}`. |
| DELETE | `/agents/{number}` | Take an agent offline. |
| GET | `/agents` | Available agents. |
| GET | `/queue/status` | Callers waiting and agents available. |
| GET | `/queue/metrics` | Average wait, connected, abandoned and abandonment rate. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Caller hears the greeting, then silence for the whole hold cycle | `HOLD_MUSIC_URL` is not reachable from the public internet, or the clip is much shorter than `HOLD_WAIT_SECS` — `<Play loop="1">` finishes and `<Wait>` holds the rest in silence | Host the clip on a public HTTPS URL and use one roughly as long as `HOLD_WAIT_SECS`, or shorten `HOLD_WAIT_SECS`. |
| Hold is silent even though `HOLD_MUSIC_URL` is blank on purpose | `.env` sets the variable to an empty string | An empty value now falls back to the built-in beep; if you edited the file, confirm the line is `HOLD_MUSIC_URL=` and restart the server. |
| Every caller reaches voicemail without any phone ringing | No agent registered and both `AGENT_NUMBER` and `FROM_NUMBER` are empty, so `next_agent_number()` returns nothing and each pass through `/queue-try-agent` burns an attempt without dialing | Register an agent with `POST /agents`, or set `AGENT_NUMBER` in `.env` and restart. |
| Agent answers, talks, and the caller is dropped back into hold music | The `action` request for `<Dial>` did not arrive or did not report `completed` — commonly a stale base URL after an ngrok restart mid-call | Restart the server and re-point the Vobiz application at the new tunnel URL, or set `PUBLIC_URL` to a stable HTTPS address. Check the `/dial-complete` log line for the status Vobiz sent. |
| Calls connect but the agent sees an unexpected caller ID | `callerId` on `<Dial>` is `FROM_NUMBER`, which is empty or is not a number your account is authorized to present | Set `FROM_NUMBER` to a Vobiz DID on your account in E.164 format. |
| `/queue/metrics` always reports `abandoned: 0` | The application's Hangup URL is not set, so `/hangup` never fires and waiting callers are never marked abandoned | Set the Hangup URL to `<base-url>/hangup` on the Vobiz application. |
| Voicemail is recorded but `/voicemail-done` logs `Duration=0s` | The final duration and file URL arrive on the `callbackUrl` request (`RecordStop`), which this app handles in `/voicemail-file` | Read `RecordingDuration`, `RecordFile`/`RecordUrl` from the `/voicemail-file` callback. See [Record](https://www.vobiz.ai/docs/xml/record). |
| Registered agents and metrics vanish | All state is in memory, so any restart clears it; running Uvicorn with multiple workers also gives each worker its own copy | Keep a single worker for the example, and move the store to Redis or Postgres for anything longer-lived. |
| Startup fails while opening the ngrok tunnel | No `NGROK_AUTH_TOKEN`, or a tunnel from a previous run is still open | Add the token to `.env`, close the old tunnel, or set `PUBLIC_URL` and skip ngrok entirely. |

## Before you go to production

- **The webhook endpoints are unauthenticated.** Anything that can reach your
  tunnel can drive the queue endpoints. Validate that requests really come from
  Vobiz before trusting them — see
  [validating callbacks](https://www.vobiz.ai/docs/concepts/validating-callbacks) —
  and serve the app over HTTPS.
- **The agent API is management surface.** `POST /agents` and
  `DELETE /agents/{number}` change where live calls are routed. Put them behind
  authentication or on a private network before running this anywhere real.
- **Voicemail contains personal data.** Recordings and the caller's number are
  personal data; the recording URL is written to the application log by
  `/voicemail-file`. Restrict who can read those logs, and set a retention
  policy for the recordings.
- **Keep credentials out of git.** `.env`, `*.pem` and `*.key` are already
  git-ignored. Only `.env.example`, with placeholder values, belongs in the
  repository.
- **ngrok URLs are public.** A tunnel is reachable by anyone who learns the
  hostname. Use it for development, and a controlled host with `PUBLIC_URL` for
  anything else.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-call-queue-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Multi-level IVR menu with VobizXML and Python](https://github.com/vobiz-ai/Vobiz-IVR-XML-Python): route callers with a menu before the queue.
- [Voicemail recording system with VobizXML](https://github.com/vobiz-ai/Vobiz-Voicemail-XML-Python): a voicemail box on its own.
- [Dial XML element: connect the call to others](https://www.vobiz.ai/docs/xml/dial): every `<Dial>` attribute.
- [Record XML element: record calls and messages](https://www.vobiz.ai/docs/xml/record): every `<Record>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-Call-Queue-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
