# Transl-AI-tor

Live speech translation for the Asia Youth Leadership Summit, between English and Vietnamese or Thai.

- **Frontend** (`frontend/`): a static page. It recognises speech in the browser (Chrome, Edge or Safari) and shows the translation as chat-style cards. Translations can be spoken aloud.
  - **Interpret** tab: one speaker, translated for the listener (optionally spoken aloud).
  - **Conversation** tab: two people, each with their own microphone. English is person 1; person 2 speaks Tiếng Việt or ไทย. Each line is shown as text in the other person's language. Nothing is read aloud.
- **Backend** (`backend/`): a FastAPI service. It checks the event passphrase and translates text through OpenRouter (default model `google/gemma-4-26b-a4b-it`).

## Setup

1. Copy `.env.example` to `.env` in the repo root and fill in:
   - `OPENROUTER_API_KEY`: your OpenRouter key
   - `APP_PASSPHRASE`: the passphrase attendees enter
   - `APP_SIGNING_SECRET`: a long random string, e.g. `python -c "import secrets; print(secrets.token_urlsafe(48))"`
   - `LLM_MODEL` (optional): any OpenRouter model id
2. Install the backend dependencies:
   ```
   pip install -r backend/requirements.txt
   ```
3. Start the backend:
   ```
   cd backend && uvicorn main:app --port 8000
   ```
4. Serve the frontend, for example:
   ```
   cd frontend && python3 -m http.server 5500
   ```
   Open http://localhost:5500/index.html and enter the passphrase.

The frontend calls the backend at `API_BASE` in `frontend/index.html`, which is set to `http://localhost:8000`. Change it when the backend is deployed.

## Deployment notes

- The microphone only works on `localhost` or over HTTPS.
- Cloud Run reads secrets from Secret Manager: `openrouter-api-key`, `app-passphrase` and `app-signing-secret`. See the `Dockerfile`.
- Speech recognition sends audio to the browser's speech service, not to this backend.
