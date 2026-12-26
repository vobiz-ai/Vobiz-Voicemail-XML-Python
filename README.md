# Voicemail recording system with VobizXML

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![Vobiz docs](https://img.shields.io/badge/Vobiz-docs-E83C00.svg)](https://www.vobiz.ai/docs/examples/vobiz-voicemail-xml-python)

Give your Vobiz number a voicemail box: callers leave a message after the beep, and each recording is saved as an MP3 you can list, play and mark as read through an API.

**Built with:** Python, VobizXML `<Speak>`, `<Record>` and `<Hangup>`, FastAPI

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/how-it-works-dark.svg">
  <img src="./assets/how-it-works-light.svg" alt="A caller dials your number, your server answers with a greeting and Record XML, and Vobiz posts the recording to your server when it ends and when the MP3 is ready.">
</picture>

1. A caller dials your number.
2. The phone network delivers the call to Vobiz.
3. Vobiz fetches `/answer` from your server.
4. Your server returns a greeting and `<Record>`, and the caller leaves a message after the beep. When they press # or hang up, Vobiz posts to `/voicemail-done` straight away, then to `/voicemail-file` with the MP3 URL when it's ready. The voicemail is saved and available through the admin API.

## Before you start

- Python 3.10 or newer.
- A Vobiz account with a phone number (DID).
- A public HTTPS URL for your server. Locally, the app opens an [ngrok](https://ngrok.com) tunnel for you; in production, set `PUBLIC_URL`.

## Run it

### 1. Clone the repo

```bash
git clone https://github.com/vobiz-ai/Vobiz-Voicemail-XML-Python.git
cd Vobiz-Voicemail-XML-Python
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

### 6. Test it

Call your number and leave a message, then press `#` or hang up. A moment later, `GET /voicemails` lists it with its MP3 URL.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `HTTP_PORT` | No | `8000` | Port the server listens on, and the port ngrok tunnels to. |
| `PUBLIC_URL` | No | Empty | Your server's public HTTPS URL. When set, ngrok is skipped and every callback URL is built from it. |
| `NGROK_AUTH_TOKEN` | No | Empty | ngrok auth token for local development. Without it, ngrok opens a short-lived anonymous tunnel. |

## Endpoints

Vobiz calls `/answer` (the **Answer URL**), `/voicemail-done`, `/voicemail-file` and `/hangup` (the **Hangup URL**). Your app uses these:

| Method | Path | Description |
|---|---|---|
| GET | `/voicemails` | Every voicemail, newest first. |
| GET | `/voicemails/stats` | Total and unread counts. |
| GET | `/voicemails/{id}` | One voicemail and its MP3 URL. |
| PATCH | `/voicemails/{id}/read` | Mark as read. |
| DELETE | `/voicemails/{id}` | Delete a voicemail. |
| GET | `/health` | Health check. |

## Troubleshooting

| Problem | Likely cause | Fix |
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
| Values in `.env` appear to be ignored | The `.env` was created somewhere other than beside `server.py`, or the process was started with the variables already set in the environment, which take precedence | Confirm `.env` sits next to `server.py`, or export the values explicitly before launching. |

## Before you go to production

A voicemail box holds personal data: the caller's phone number, their voice, and whatever they chose to say — which in a support or sales context frequently includes account numbers, addresses, and health or financial details. Treat this example as a starting point that needs hardening before it holds anyone's real messages.

- **The recording URL is a resource locator, not a secret.** Anyone who obtains it may be able to fetch the audio. Do not paste it into shared chat channels, ticket bodies, analytics events, or third-party logs, and do not expose it on an unauthenticated endpoint. Prefer downloading the file once from the file-ready callback into storage you control, then serving it through your own authenticated, time-limited link.
- **The management API is unauthenticated in this example.** `GET /voicemails` and `GET /voicemails/{id}` return caller numbers and recording URLs to anyone who can reach the port, and `DELETE` destroys records. Put authentication and authorization in front of these routes — or remove them entirely — before deploying anywhere reachable.
- **Verify inbound webhooks.** `/answer`, `/voicemail-done`, and `/voicemail-file` accept any POST. Restrict them to Vobiz traffic, and treat every form field as untrusted input rather than interpolating it into XML, SQL, or shell commands.
- **Set a retention policy.** There is none here — records live until the process restarts or someone calls `DELETE`. Decide how long voicemails and their audio may be kept, write it down, and enforce it with a scheduled deletion job covering both your database and your object storage. Deleting the row without deleting the audio is not deletion.
- **Announce recording.** Several jurisdictions require callers to be told before recording begins, and some require consent. The greeting in `/answer` states that a message is being taken and `playBeep="true"` gives an audible cue; confirm the wording meets the rules where your callers are.
- **Keep credentials out of the repository.** `.env` is already gitignored along with `*.pem`, `*.key`, and `*.ppk`. Use your platform's secret manager in deployed environments rather than a file on disk.
- **Terminate TLS.** Vobiz should reach your webhooks over HTTPS. ngrok provides this for local development; in a deployed environment put the app behind a TLS-terminating proxy and set `PUBLIC_URL` to the `https://` origin.
- **Do not log message content.** The current logging records call metadata and the recording URL. If you add transcription, resist logging the transcript — that is the most sensitive artefact in the whole flow.

## Learn more

- [Docs page for this example](https://www.vobiz.ai/docs/examples/vobiz-voicemail-xml-python)
- [Reference](./REFERENCE.md): the full call flow, file layout, endpoints and customization notes
- [Call queue with hold music and voicemail](https://github.com/vobiz-ai/Vobiz-Call-Queue-XML-Python): offer voicemail when no agent answers.
- [Multi-level IVR menu with VobizXML and Python](https://github.com/vobiz-ai/Vobiz-IVR-XML-Python): add a menu in front of the voicemail box.
- [Record XML element: record calls and messages](https://www.vobiz.ai/docs/xml/record): every `<Record>` attribute.
- [Speak XML element: read text aloud on a call](https://www.vobiz.ai/docs/xml/speak): every `<Speak>` attribute.

## Support

- **A problem with this example:** [open an issue](https://github.com/vobiz-ai/Vobiz-Voicemail-XML-Python/issues).
- **Your account, your numbers or a live call:** in the [Vobiz Console](https://console.vobiz.ai), click **Support** > **Submit a Ticket**. Include the call UUID and the time of the call. Never share your Auth Token.
- **Platform status:** [status.vobiz.ai](https://status.vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz

**Maintainer:** Piyush Sahoo · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)
