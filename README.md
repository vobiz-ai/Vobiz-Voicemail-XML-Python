# Vobiz XML — Voicemail / Leave a Message

A runnable Python (FastAPI) sample that answers an inbound Vobiz call, records the caller's message with Vobiz XML `<Record>`, and handles the two separate callbacks the recording lifecycle produces — one when recording stops, and one when the audio file is ready to download.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)
[![Docs](https://img.shields.io/badge/docs-docs.vobiz.ai-4c1.svg)](https://docs.vobiz.ai/xml/record)

## Overview

Voicemail looks like the simplest possible telephony feature: greet the caller, record what they say, hang up. In practice the part that trips people up is that recording is not a single event. When a caller stops speaking, the media has ended but the audio file has not been written, encoded, and published yet. If your application tries to fetch the recording at the moment the caller hangs up, it will often reach for a URL that is not yet serving bytes.

Vobiz models this honestly with two distinct hooks on the `<Record>` element. The `action` URL fires at the start of the recording event and carries the `RecordingID` you use to correlate everything that follows. The `callbackUrl` fires afterwards with `Event=RecordStop`, the final duration, and the file URL. This example wires both, keeps a record keyed by `CallUUID`, and patches the recording URL onto that record when the file-ready callback lands — so the flow is correct regardless of how long encoding takes.

Alongside the two webhooks, the app exposes a small management API over the stored voicemails: list them newest-first, fetch one, mark it read, delete it, and read total/unread counts. That gives you something concrete to point a dashboard or an internal tool at while you are still evaluating, rather than reading callback payloads out of a log file.

What you have at the end is a working inbound voicemail box you can call from a real phone, plus a clearly marked seam — `/voicemail-file` — where downloading, transcription, storage, and notification belong in your own build.

## What you can build with it

- **After-hours voicemail for a support line.** Route inbound calls to this app outside business hours, and let callers leave a message instead of hitting a busy tone.
- **Sales lead capture.** Record the caller's name and requirement, then push the recording URL and caller ID into a CRM from the file-ready callback.
- **Overflow handling for a call queue.** When every agent is busy, hand the caller off to a recorded message rather than dropping them.
- **A voicemail-to-text pipeline.** The file-ready callback is the natural place to fetch the MP3 and send it to a transcription service; the store already carries a `transcription` field waiting to be populated.
- **Complaint or feedback intake.** Give customers a number where they can leave a spoken report, and give your team a list endpoint with unread counts.
- **A test harness for recording behaviour.** Change `maxLength`, `timeout`, and `finishOnKey` and watch which `RecordingEndReason` your callback receives.

## How it works

A caller dials your Vobiz number. Vobiz requests the Answer URL on your application, which is this app's `POST /answer`. The app returns XML: a `<Speak>` greeting, then a `<Record>` element carrying both callback URLs.

Recording begins after the beep and ends when one of three things happens — the caller presses `*` (`finishOnKey`), stays silent for five seconds (`timeout`), or reaches sixty seconds (`maxLength`). At that point Vobiz requests the `action` URL, `/voicemail-done`. Because the element sets `redirect="true"`, Vobiz executes the XML that handler returns, which is how the caller hears the "thank you for your message" confirmation before hangup.

Separately, once the MP3 has been finalised, Vobiz posts to the `callbackUrl`, `/voicemail-file`. This is the request that carries the definitive recording URL and final duration. The handler looks up the existing voicemail by `CallUUID` and updates its `record_url`.

```
Caller dials your Vobiz number
        │
        ▼
POST /answer
  └── <Speak> greeting: "Leave a message after the beep. Press star when finished."
        └── <Record maxLength="60" timeout="5" finishOnKey="*"
                    playBeep="true" fileFormat="mp3" redirect="true">
              │
              ├── action ──────────► POST /voicemail-done   (recording stopped)
              │                        ├── store.save(CallUUID, From, duration, url)
              │                        └── returns XML: <Speak> thanks → <Hangup/>
              │
              └── callbackUrl ─────► POST /voicemail-file   (MP3 finalised)
                                       ├── store.update_url(CallUUID, RecordUrl)
                                       └── returns "OK"  (no XML — call is over)
        │
        ▼
POST /hangup   (call ended — logged)

Your app reads:  GET /voicemails · GET /voicemails/{id} · GET /voicemails/stats
                 PATCH /voicemails/{id}/read · DELETE /voicemails/{id}
```

The two callbacks are independent HTTP requests. `/voicemail-done` is on the call's critical path — the caller is still on the line waiting for its XML response, so keep it fast. `/voicemail-file` is off the critical path; the call has already ended, and its response body is not interpreted as XML. Anything slow — downloading the audio, transcribing, uploading to object storage, sending email — belongs there.

## Architecture

| File | Responsibility |
| --- | --- |
| `server.py` | FastAPI application. Defines the two Vobiz webhook handlers, the `/hangup` and `/health` endpoints, the voicemail management API, ngrok tunnel bootstrap, and the `main()` entry point that resolves `BASE_URL` before starting uvicorn. |
| `voicemail_store.py` | `Voicemail` dataclass and the in-memory `VoicemailStore`. Holds two dictionaries — `id → Voicemail` and `call_uuid → id` — so the file-ready callback can find the record created by the action callback. Provides `save`, `update_url`, `get`, `list_all`, `mark_read`, `delete`, and `stats`. |
| `requirements.txt` | Pinned dependencies. |
| `.env.example` | Template for local configuration; copy to `.env`. |
| `.gitignore` | Excludes `.env`, virtualenvs, logs, and key material from version control. |
| `LICENSE` | MIT licence text. |

Two implementation details are worth knowing before you read the code. First, `GET /voicemails/stats` is declared *above* `GET /voicemails/{vm_id}`; FastAPI matches routes in declaration order, so the literal path has to come first or `stats` would be captured as an ID. Second, `BASE_URL` is a module-level global assigned inside `main()`, which is why the XML templates can interpolate the public URL at request time.

## Prerequisites

- **A Vobiz account** with an inbound number. Sign up at [vobiz.ai](https://vobiz.ai).
- **A Vobiz application** whose Answer URL points at this app's `/answer` endpoint, with the number attached to it. See [Applications](https://docs.vobiz.ai/applications), [Create an application](https://docs.vobiz.ai/applications/create-application), and [Attach a number](https://docs.vobiz.ai/applications/attach-number).
- **Python 3.10 or newer.** The store uses builtin generic annotations (`dict[str, Voicemail]`), and the pinned FastAPI and Pydantic versions target modern Python.
- **A public HTTPS URL.** Vobiz has to reach your webhooks from the internet. For local development the app opens an [ngrok](https://ngrok.com) tunnel for you; an ngrok auth token is optional but recommended, since anonymous tunnels are rate-limited and short-lived. In a deployed environment, set `PUBLIC_URL` instead and skip the tunnel entirely.
- **A phone** to call the number with, to see the flow end to end.

## Setup

1. **Clone the repository.**

   ```bash
   git clone https://github.com/vobiz-ai/Vobiz-Voicemail-XML-Python.git
   cd Vobiz-Voicemail-XML-Python
   ```

2. **Create and activate a virtual environment.**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   ```

3. **Install the dependencies.**

   ```bash
   pip install -r requirements.txt
   ```

4. **Create your configuration file.**

   ```bash
   cp .env.example .env
   ```

   Note that `server.py` loads its dotenv file from `../../.env` — the example was extracted from a multi-example workspace and kept that path. If you are running the repository standalone, either export the variables in your shell, or change the `load_dotenv` call at the top of `server.py` to `load_dotenv()` so it picks up the `.env` beside `server.py`. Every variable also has a working default, so the app starts with no configuration at all.

5. **Start the app** and note the public URL it prints.

   ```bash
   python server.py
   ```

6. **Point your Vobiz application at it.** Set the application's Answer URL to `<public-url>/answer` (method `POST`) and its Hangup URL to `<public-url>/hangup`, then attach your inbound number to that application.

7. **Call the number** and leave a message.

## Configuration

Every variable the code actually reads, all of them optional:

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `HTTP_PORT` | No | `8000` | Port uvicorn binds on, and the port ngrok tunnels to. Read once at import. |
| `PUBLIC_URL` | No | *(empty)* | Publicly reachable base URL of this app, without a trailing slash — it is stripped if you include one. When set, the app uses it as `BASE_URL` and does not start an ngrok tunnel. Set this in any deployed environment. |
| `NGROK_AUTH_TOKEN` | No | *(empty)* | ngrok auth token. Only used when `PUBLIC_URL` is empty. Without it, `pyngrok` opens an anonymous tunnel, which is fine for a quick test but is rate-limited and expires sooner. |

The app itself makes no outbound Vobiz API calls — it only responds to inbound webhooks with XML — so no Vobiz auth credentials are needed to run it. You will need your credentials in the Vobiz console to create the application and attach the number, and you will need them again if you extend the example to call the [recording APIs](https://docs.vobiz.ai/recording/list-all-recordings).

Dependencies, from `requirements.txt`:

| Package | Version | Why it is here |
| --- | --- | --- |
| `fastapi` | `0.128.8` | HTTP framework serving the webhooks and management API. |
| `uvicorn[standard]` | `0.39.0` | ASGI server started from `main()`. |
| `python-multipart` | `0.0.20` | Required by FastAPI to parse the `application/x-www-form-urlencoded` bodies Vobiz posts. Without it, `await request.form()` fails. |
| `python-dotenv` | `1.2.1` | Loads the `.env` file. |
| `pyngrok` | `7.5.1` | Opens the local development tunnel. |
| `requests` | `2.32.5` | Not imported by the current code; included for the recording-download step sketched in `/voicemail-file`. |
| `pydantic` | `2.9.2` | FastAPI's data layer. |

## Running it

```bash
source .venv/bin/activate
python server.py
```

On startup you should see the banner, with the tunnel URL if ngrok is in use:

```
2026-01-01 10:00:00 [INFO] ngrok tunnel: https://<subdomain>.ngrok-free.app
2026-01-01 10:00:00 [INFO] ============================================================
2026-01-01 10:00:00 [INFO]   02 — Voicemail
2026-01-01 10:00:00 [INFO]   Answer URL     : https://<subdomain>.ngrok-free.app/answer
2026-01-01 10:00:00 [INFO]   Hangup URL     : https://<subdomain>.ngrok-free.app/hangup
2026-01-01 10:00:00 [INFO]   List voicemails: GET https://<subdomain>.ngrok-free.app/voicemails
2026-01-01 10:00:00 [INFO]   Stats          : GET https://<subdomain>.ngrok-free.app/voicemails/stats
2026-01-01 10:00:00 [INFO] ============================================================
```

Confirm the app is up:

```bash
curl -s http://localhost:8000/health
# {"status":"ok","base_url":"https://...","example":"02_voicemail","total":0,"unread":0,"read":0}
```

Now call your Vobiz number, listen for the beep, leave a message, and press `*`. Watch the log — you should see three lines, in this order:

```
[INFO] Incoming call — CallUUID=..., From=+15550003333
[INFO] Voicemail saved — id=..., From=+15550003333, Duration=12s, Reason=FinishedOnKey, URL=...
[INFO] Voicemail MP3 ready — CallUUID=..., Duration=12s, URL=https://.../....mp3
```

The third line may arrive a moment after the caller has already hung up. That gap is the whole reason the second callback exists.

Then read the mailbox back:

```bash
curl -s http://localhost:8000/voicemails | python -m json.tool
curl -s http://localhost:8000/voicemails/stats
curl -s -X PATCH http://localhost:8000/voicemails/<id>/read
curl -s -X DELETE http://localhost:8000/voicemails/<id>
```

FastAPI's interactive docs are available at `http://localhost:8000/docs` if you would rather click through the management API.

You can also exercise the webhooks without placing a call:

```bash
curl -s -X POST http://localhost:8000/answer \
  -d 'CallUUID=test-uuid-1' -d 'From=+15550003333'

curl -s -X POST http://localhost:8000/voicemail-done \
  -d 'CallUUID=test-uuid-1' -d 'From=+15550003333' \
  -d 'RecordingDuration=12' -d 'RecordingEndReason=FinishedOnKey'

curl -s -X POST http://localhost:8000/voicemail-file \
  -d 'CallUUID=test-uuid-1' -d 'RecordingDuration=12' \
  -d 'RecordUrl=https://example.com/recording.mp3'
```

## Reference

### HTTP endpoints

**Called by Vobiz**

| Method | Path | Returns | Description |
| --- | --- | --- | --- |
| `POST` | `/answer` | XML | Answer URL. Speaks the greeting and returns the `<Record>` element that starts the voicemail. |
| `POST` | `/voicemail-done` | XML | The `<Record>` `action` URL. Fires when recording stops. Creates the voicemail record, then returns the confirmation XML the caller hears. |
| `POST` | `/voicemail-file` | `OK` | The `<Record>` `callbackUrl`. Fires when the MP3 is finalised. Updates the stored recording URL. Plain-text response — the call has already ended. |
| `POST` | `/hangup` | `OK` | Hangup URL. Logs `CallUUID` and `Duration`. |

**Called by your application**

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/voicemails` | All voicemails as JSON, newest first. |
| `GET` | `/voicemails/{id}` | One voicemail. `404` if unknown. |
| `GET` | `/voicemails/stats` | `{"total", "unread", "read"}`. |
| `PATCH` | `/voicemails/{id}/read` | Marks one voicemail read. `404` if unknown. |
| `DELETE` | `/voicemails/{id}` | Removes one voicemail from the store. `404` if unknown. |
| `GET` | `/health` | Liveness plus the resolved `base_url` and the store counts. |

### Voicemail JSON shape

```json
{
  "id": "0f5d8c2e-....",
  "call_uuid": "....",
  "from": "+15550003333",
  "duration_secs": 12,
  "record_url": "https://.../....mp3",
  "timestamp": "2026-01-01T10:00:00.000000",
  "is_read": false,
  "transcription": null
}
```

### XML elements used

| Element | Where | Notes |
| --- | --- | --- |
| [`<Speak>`](https://docs.vobiz.ai/xml/speak) | `/answer`, `/voicemail-done` | Text-to-speech. Both uses set `voice="WOMAN"` and `language="en-US"`. |
| [`<Record>`](https://docs.vobiz.ai/xml/record) | `/answer` | Captures the caller's message. Attributes used below. |
| [`<Hangup>`](https://docs.vobiz.ai/xml/hangup) | `/answer`, `/voicemail-done` | Ends the call. |

### `<Record>` attributes set by this example

| Attribute | Value here | Meaning |
| --- | --- | --- |
| `action` | `{BASE_URL}/voicemail-done` | URL requested for the recording event. |
| `method` | `POST` | HTTP method for the action request. |
| `maxLength` | `60` | Hard ceiling on recording length, in seconds. Ending here reports `RecordingEndReason=maxLength`. Raise it if callers are being cut off. |
| `timeout` | `5` | Maximum *silence* before the recording ends — not a total duration cap. Ending here reports `RecordingEndReason=RecordingTimeout`. Five seconds is deliberately tight; loosen it if callers pause to think. |
| `finishOnKey` | `*` | Only `*` stops the recording. The platform default is any of `1234567890*#`, so narrowing it here means digits pressed mid-message do not cut the caller off. Ending here reports `RecordingEndReason=FinishedOnKey`. |
| `playBeep` | `true` | Plays a beep before recording starts. |
| `fileFormat` | `mp3` | Output format. `wav` is the alternative. |
| `redirect` | `true` | Vobiz executes the XML returned by `action`. This is what lets `/voicemail-done` speak the confirmation and hang up. With `false`, the action response would be ignored for call control. |
| `callbackUrl` | `{BASE_URL}/voicemail-file` | URL that receives `Event=RecordStop` once the file is ready. |

### The two-callback lifecycle

This is the part worth reading twice.

| | `action` → `/voicemail-done` | `callbackUrl` → `/voicemail-file` |
| --- | --- | --- |
| Fires when | The recording event begins/stops on the call | The recording file has been finalised |
| Caller state | Still on the line, waiting | Call has ended |
| Response is used for call control | Yes, because `redirect="true"` | No |
| Reliably carries | `CallUUID`, `RecordingID`, standard call parameters | `Event=RecordStop`, `RecordingID`, `RecordFile` / `RecordUrl`, `RecordingDuration`, `RecordingDurationMs`, `RecordingStartMs`, `RecordingEndMs`, `RecordingEndReason` |
| Right work to do here | Correlate by `RecordingID` / `CallUUID`, write a row, answer fast | Download the audio, transcribe, upload to storage, notify |

The rule that follows: **treat the file-ready callback as the source of truth for the recording URL.** Other recording fields may be absent or incomplete in the action request, and it is not proof the file is downloadable. That is precisely why `VoicemailStore` maintains a `call_uuid → id` index — `/voicemail-done` creates the record with whatever it has, and `/voicemail-file` calls `update_url()` to overwrite `record_url` with the definitive value.

One naming detail to carry into your own code: the completed-recording callback may return the file location under `RecordFile` or under `RecordUrl`. This example reads `RecordUrl`; if you see an empty URL after the file-ready callback, read both keys and take whichever is populated.

`RecordingEndReason` values you can expect: `RecordingTimeout` (silence hit `timeout`), `maxLength` (hit the length ceiling), `FinishedOnKey` (caller pressed `*`), `HungUp` (caller hung up).

Further reading: [Record element reference](https://docs.vobiz.ai/xml/record) · [Record a voicemail](https://docs.vobiz.ai/xml/record/record-a-voicemail) · [Download a recording](https://docs.vobiz.ai/recording/download-recording) · [List all recordings](https://docs.vobiz.ai/recording/list-all-recordings)

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Nothing happens when you call the number; no `Incoming call` log line | The Vobiz application's Answer URL does not point at this app, or the number is not attached to that application | Set the Answer URL to `<public-url>/answer` with method `POST` and attach the number to the application. Confirm the URL by calling it yourself: `curl -X POST <public-url>/answer` should return XML. |
| Caller hears the greeting, then the call drops before the beep | `BASE_URL` was empty when the XML was rendered, so `action` and `callbackUrl` are relative paths Vobiz cannot request | `BASE_URL` is set in `main()`. Always start the app with `python server.py`, not by pointing uvicorn at `server:app` directly — the latter skips `main()` and leaves `BASE_URL` empty. Alternatively set `PUBLIC_URL` and adapt the startup. |
| Caller hears "We did not receive a recording. Goodbye!" | The `<Record>` element produced no recording, so the flow fell through to the next elements — usually the caller stayed silent past the 5-second `timeout` before saying anything | Raise `timeout` in the `<Record>` element in `/answer`. Check the `RecordingEndReason` on the callback to confirm which limit fired. |
| Caller gets cut off mid-message | `maxLength="60"` reached, reported as `RecordingEndReason=maxLength` | Raise `maxLength` in `/answer`. Sixty seconds is short for a detailed message. |
| `/voicemail-done` arrives but `/voicemail-file` never does | The file-ready callback cannot reach your app — a tunnel that rotated its URL after the XML was rendered, or a firewall in a deployed environment | Keep the process running for the whole call. If ngrok restarted, the old tunnel URL baked into the XML is dead; restart and re-point the application. In a deployed setup, confirm `PUBLIC_URL` is externally reachable over HTTPS. |
| `record_url` is empty in `GET /voicemails` after the file-ready callback | The callback delivered the location under `RecordFile` rather than `RecordUrl`, or `/voicemail-file` arrived before `/voicemail-done` had created the record | Read both `RecordFile` and `RecordUrl` in `/voicemail-file`. For the ordering case, have `update_url` create the record when the `call_uuid` is not yet in the index instead of returning silently. |
| `GET /voicemails/stats` returns `404 Voicemail not found` | Route ordering — `/voicemails/{vm_id}` was matched before the literal `/voicemails/stats` | Keep the `stats` route declared above the `{vm_id}` route in `server.py`, as it is now. |
| Voicemail list is empty after a restart | The store is in memory only; `VoicemailStore` holds plain dictionaries | Expected for the example. Swap `VoicemailStore` for a database-backed implementation, keeping the same method surface. |
| `Form data requires "python-multipart"` on the first webhook | Dependencies not installed, or installed into a different interpreter | Activate the virtual environment and re-run `pip install -r requirements.txt`. |
| Values in `.env` appear to be ignored | `server.py` calls `load_dotenv(dotenv_path="../../.env")`, which does not resolve to the `.env` beside `server.py` | Export the variables in your shell, or change that call to `load_dotenv()`. |

## Security notes

A voicemail box holds personal data: the caller's phone number, their voice, and whatever they chose to say — which in a support or sales context frequently includes account numbers, addresses, and health or financial details. Treat this example as a starting point that needs hardening before it holds anyone's real messages.

- **The recording URL is a resource locator, not a secret.** Anyone who obtains it may be able to fetch the audio. Do not paste it into shared chat channels, ticket bodies, analytics events, or third-party logs, and do not expose it on an unauthenticated endpoint. Prefer downloading the file once from the file-ready callback into storage you control, then serving it through your own authenticated, time-limited link.
- **The management API is unauthenticated in this example.** `GET /voicemails` and `GET /voicemails/{id}` return caller numbers and recording URLs to anyone who can reach the port, and `DELETE` destroys records. Put authentication and authorisation in front of these routes — or remove them entirely — before deploying anywhere reachable.
- **Verify inbound webhooks.** `/answer`, `/voicemail-done`, and `/voicemail-file` accept any POST. Restrict them to Vobiz traffic, and treat every form field as untrusted input rather than interpolating it into XML, SQL, or shell commands.
- **Set a retention policy.** There is none here — records live until the process restarts or someone calls `DELETE`. Decide how long voicemails and their audio may be kept, write it down, and enforce it with a scheduled deletion job covering both your database and your object storage. Deleting the row without deleting the audio is not deletion.
- **Announce recording.** Several jurisdictions require callers to be told before recording begins, and some require consent. The greeting in `/answer` states that a message is being taken and `playBeep="true"` gives an audible cue; confirm the wording meets the rules where your callers are.
- **Keep credentials out of the repository.** `.env` is already gitignored along with `*.pem`, `*.key`, and `*.ppk`. Use your platform's secret manager in deployed environments rather than a file on disk.
- **Terminate TLS.** Vobiz should reach your webhooks over HTTPS. ngrok provides this for local development; in a deployed environment put the app behind a TLS-terminating proxy and set `PUBLIC_URL` to the `https://` origin.
- **Do not log message content.** The current logging records call metadata and the recording URL. If you add transcription, resist logging the transcript — that is the most sensitive artefact in the whole flow.

## Roadmap

> Planned improvements to this example. Ideas and pull requests are welcome —
> open an issue to discuss anything here.

- [ ] Persist voicemails to a real database so the mailbox survives a restart, keeping the existing `VoicemailStore` method surface as the interface.
- [ ] Download the MP3 in `/voicemail-file` and upload it to object storage, so the audio is under your own retention and access control rather than referenced by URL.
- [ ] Add a transcription step and populate the `transcription` field already present on the `Voicemail` dataclass, plus a search endpoint over the resulting text.
- [ ] Fan out notifications when a voicemail lands — email, Slack, or a CRM webhook — from the file-ready callback, with retries so a failed notification is not lost.
- [ ] Handle callback ordering and duplicates: create the record if `/voicemail-file` arrives first, make both handlers idempotent, and read `RecordFile` as well as `RecordUrl`.
- [ ] Add authentication to the management API and a scheduled retention job that expires both records and stored audio.
- [ ] Add a test suite covering XML generation and both webhook handlers, driven by recorded form payloads, and wire it into CI.
- [ ] Add structured logging and metrics — recordings per hour, end-reason breakdown, callback latency — so the two-callback lifecycle is observable in production.

## Contributing

Issues and pull requests are welcome. If you are changing behaviour, please describe the call flow you tested against — the number of callbacks and their order matter here more than usual.

Before opening a pull request:

```bash
pip install -r requirements.txt
python -c "import server"                       # import-time errors
python server.py                                # boots and prints the banner
curl -s http://localhost:8000/health            # returns status ok
```

Then exercise both webhooks with the `curl` commands in [Running it](#running-it), and confirm `GET /voicemails` reflects what you sent. Keep the example dependency-light and readable — it is documentation that happens to run.

## License

Released under the [MIT License](./LICENSE) © Vobiz.

MIT is permissive: you may use, modify, and redistribute this code, including in
closed-source commercial products, provided the copyright notice and licence text
are retained. There is no warranty. If your organisation needs a different
licensing arrangement, contact [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice and SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)
