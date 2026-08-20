# Vobiz XML — Voicemail / Leave a Message

A runnable Python (FastAPI) sample app that uses Vobiz XML to record a caller's voicemail and notify your system via two callbacks — one immediately when recording ends, and one when the MP3 file is ready to download.

## Call Flow

```
/answer
  └── Greeting: "Please leave a message after the beep. Press * when done."
        └── <Record maxLength="60" finishOnKey="*" playBeep="true">
              ├── action → /voicemail-done   (fires immediately on stop)
              │     └── "Thank you for your message of X seconds." → Hangup
              └── callbackUrl → /voicemail-file  (fires when MP3 is ready)
                    └── Download / process recording here
```

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/answer` | Entry point — plays greeting and starts recording |
| POST | `/voicemail-done` | Action URL — fires immediately when recording ends |
| POST | `/voicemail-file` | Callback URL — fires when MP3 file is ready |
| POST | `/hangup` | Call ended webhook |
| GET  | `/health` | Health check |

## Webhook Data

### `/voicemail-done` receives:
| Field | Description |
|-------|-------------|
| `RecordUrl` | URL to download the recording |
| `RecordingDuration` | Duration in seconds |
| `RecordingID` | Unique ID for this recording |
| `RecordingEndReason` | `finishKey`, `timeout`, `maxLength`, or `hangup` |
| `CallUUID` | Unique call identifier |

### `/voicemail-file` receives:
Same fields as above — use `RecordUrl` to download the MP3.

## Extending This Example

In `voicemail-file`, you can:
- Upload to AWS S3
- Transcribe with OpenAI Whisper
- Send email notification with the recording link
- Push to Slack or a CRM

## Setup

```bash
cp .env.example .env
# Edit .env with your values
pip install -r requirements.txt
python server.py
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `VOBIZ_AUTH_ID` | Yes | Vobiz account auth ID |
| `VOBIZ_AUTH_TOKEN` | Yes | Vobiz account auth token |
| `HTTP_PORT` | No | Server port (default: `8000`) |
| `PUBLIC_URL` | No | Production URL — skips ngrok if set |
| `NGROK_AUTH_TOKEN` | No | ngrok auth token for local dev |

## XML Elements Used

- `<Speak>` — greeting message
- `<Record maxLength action callbackUrl finishOnKey playBeep fileFormat>` — records caller audio
- `<Hangup>` — ends the call

---

## Built by Team Vobiz

[Vobiz](https://vobiz.ai) is a programmable voice & SIP-trunking platform for
voice APIs, SIP trunking, and AI voice agents. This repository is built and
maintained by the Vobiz team.

**Maintainer:** Piyush Sahoo — [piyush@vobiz.ai](mailto:piyush@vobiz.ai) · [LinkedIn](https://www.linkedin.com/in/piyush-s713/)

Questions, or want to talk through an integration? Open an issue on this repo,
or reach out directly at [piyush@vobiz.ai](mailto:piyush@vobiz.ai).

**Useful links:** [Docs](https://docs.vobiz.ai) · [API reference](https://docs.vobiz.ai/api-reference) · [Sign up](https://vobiz.ai)

## License

[MIT](./LICENSE) © Vobiz
