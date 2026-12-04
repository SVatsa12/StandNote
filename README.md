# StandNote

StandNote is a Chrome extension, FastAPI backend, and React web dashboard for recording, transcribing, and summarizing live meetings. It is built for individuals and teams who want automated meeting transcripts and concise summaries stored in PostgreSQL without manual note-taking.

## Features

- **Live Audio Capture**: The Chrome extension records either active browser tab audio via `chrome.tabCapture` or microphone audio via `navigator.mediaDevices.getUserMedia` inside a Manifest V3 offscreen document.
- **Real-Time WebSocket Streaming**: Captured WebM/Opus audio chunks are streamed from the extension background service worker to the FastAPI WebSocket endpoint (`/api/v1/ws/live-meeting`).
- **Speech-to-Text with Groq Whisper**: The backend normalizes incoming audio to 16 kHz mono WAV using `pydub` and transcribes it with Groq's `whisper-large-v3-turbo` model.
- **AI Meeting Summarization**: Completed transcripts are summarized in plain text using Groq's `llama-3.3-70b-versatile` model.
- **Persistent Storage**: Users, meetings, live meeting transcripts, and summaries are stored in Supabase (PostgreSQL) via SQLAlchemy and `psycopg2-binary`.
- **Web Dashboard & Auth**: A React and Vite frontend provides JWT-authenticated access to live meeting status, saved transcripts, summaries, and file-based transcription/summarization tools.

## Architecture Overview

```mermaid
flowchart LR
    A[Chrome Extension<br/>Popup & Offscreen Doc] -->|WebM/Opus chunks over WSS| B[FastAPI Backend<br/>Render]
    B -->|Audio transcription<br/>whisper-large-v3-turbo| C[Groq API]
    B -->|Transcript summarization<br/>llama-3.3-70b-versatile| C
    B -->|SQLAlchemy + psycopg2-binary| D[Supabase<br/>PostgreSQL]
    E[React Dashboard<br/>Frontend] -->|REST & WSS| B
```

1. **Chrome Extension (`chrome-extension/`)**: The popup collects the meeting title and audio source (`tab` or `mic`). For microphone mode, the popup requests permission first before the background service worker opens `offscreen.html` and starts `MediaRecorder`.
2. **FastAPI Backend (`Backend/`)**: Receives binary audio chunks over `/api/v1/ws/live-meeting`, converts the buffered audio with `pydub`, sends it to Groq Whisper for transcription, summarizes the result, saves the record to PostgreSQL, and broadcasts the final transcript and summary to connected listener clients.
3. **Groq API**: Handles speech-to-text (`whisper-large-v3-turbo`) and transcript summarization (`llama-3.3-70b-versatile`).
4. **Supabase (PostgreSQL)**: Stores user accounts (`users`), meeting records (`meetings`), and live meeting sessions (`live_meetings`).

## Tech Stack

| Layer | Technology |
| --- | --- |
| Browser Extension | Chrome Manifest V3, Offscreen API, `tabCapture`, `getUserMedia`, WebSockets |
| Backend API | Python 3.11 (`3.11.9`), FastAPI, Uvicorn, `pydub`, `python-dotenv` |
| Authentication | JWT (`python-jose`), `passlib`, `bcrypt` |
| AI / Speech-to-Text | Groq SDK (`whisper-large-v3-turbo`, `llama-3.3-70b-versatile`) |
| Database | Supabase (PostgreSQL), SQLAlchemy, `psycopg2-binary` |
| Frontend | React 19, Vite, Tailwind CSS, React Router, Axios |
| Deployment | Render (Backend), Vercel (Frontend) |

## Prerequisites

- Python `3.11.9` (see `Backend/.python-version`)
- Node.js and npm (only required if running or building `Frontend/` locally)
- Google Chrome (for loading the unpacked Manifest V3 extension)
- FFmpeg installed on the host machine (required by `pydub` for audio decoding/conversion)
- A Groq API key
- A Supabase project with PostgreSQL connection credentials

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/SVatsa12/StandNote.git
cd StandNote
```

### 2. Backend Setup

Navigate to the backend directory and create a virtual environment:

```bash
cd Backend
python -m venv venv
```

Activate the virtual environment:

- Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

- macOS / Linux:

```bash
source venv/bin/activate
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file inside `Backend/` with your database and Groq credentials (see the [Environment Variables](#environment-variables) table below).

Start the FastAPI development server:

```bash
uvicorn app.main:app --reload
```

The API will be available at `http://127.0.0.1:8000` with routes mounted under `/api/v1`.

*(Optional) To run the React frontend locally:*

```bash
cd Frontend
npm install
npm run dev
```

### 3. Load the Unpacked Extension in Chrome

1. Open Chrome and navigate to `chrome://extensions`.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click **Load unpacked**.
4. Select the `chrome-extension/` directory from the cloned repository.

## Environment Variables

Configure these variables in `Backend/.env` for local development and in the Render dashboard for production. Never commit real credentials to version control.

| Name | Purpose | Example Placeholder |
| --- | --- | --- |
| `DB_USER` | Supabase / PostgreSQL database user | `postgres.yourprojectref` |
| `DB_PASSWORD` | Supabase / PostgreSQL database password | `your_database_password` |
| `DB_HOST` | Supabase / PostgreSQL host address | `aws-0-region.pooler.supabase.com` |
| `DB_PORT` | PostgreSQL port (defaults to `5432` if unset) | `5432` |
| `DB_NAME` | PostgreSQL database name | `postgres` |
| `GROQ_API_KEY` | API key for Groq Whisper transcription and LLaMA summarization | `gsk_your_groq_api_key` |

## Deployment Notes (Render)

The FastAPI backend is configured for deployment on Render:

- **Root Directory**: `Backend`
- **Build Command**:

```bash
pip install -r requirements.txt
```

- **Start Command**:

```bash
uvicorn app.main:app --host 0.0.0.0 --port $PORT
```

- **Required Environment Variables**: Set `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`, and `GROQ_API_KEY` in the Render service environment settings.
- **Database Initialization**: On startup, `Backend/app/main.py` runs `Base.metadata.create_all(bind=engine)` to create the `users`, `meetings`, and `live_meetings` tables if they do not already exist.

## Project Structure

```text
StandNote/
├── Backend/
│   ├── app/
│   │   ├── api/v1/
│   │   │   ├── endpoints/          # Auth, meetings, live WebSocket, transcription, summarization routers
│   │   │   └── api_v1.py           # Aggregates all /api/v1 routers
│   │   ├── models/                 # SQLAlchemy models (User, Meeting, LiveMeeting)
│   │   ├── schemas/                # Pydantic schemas
│   │   ├── services/               # Auth, meeting, and Groq AI services
│   │   ├── utils/                  # JWT/password utilities and file handling
│   │   ├── database.py             # PostgreSQL engine and session configuration
│   │   └── main.py                 # FastAPI app, CORS, and startup table creation
│   ├── .python-version             # Python 3.11.9
│   └── requirements.txt
├── Frontend/
│   ├── src/
│   │   ├── api/                    # Axios/fetch API clients
│   │   ├── components/             # Dashboard, summarizer, transcriber, and UI components
│   │   ├── pages/                  # Dashboard, LiveMeetingPage, Login, Signup, etc.
│   │   └── router/                 # React Router configuration
│   ├── package.json
│   └── vite.config.js
└── chrome-extension/
    ├── popup/                      # Extension popup UI and mic permission pre-check
    ├── scripts/                    # Content scripts
    ├── background.js               # Service worker managing WebSocket and offscreen lifecycle
    ├── manifest.json               # Chrome Manifest V3 configuration
    ├── offscreen.html              # Offscreen document host
    └── offscreen.js                # MediaRecorder audio capture (tab and mic)
```

## Troubleshooting

### Microphone Permission Issues in Chrome

- **Symptom**: Recording in microphone mode fails with `NotAllowedError`, `PermissionDeniedError`, or "Microphone permission is required for mic recording."
- **Cause**: Chrome offscreen documents cannot display permission prompts directly. The extension popup (`chrome-extension/popup/popup.js`) must obtain microphone access first via `navigator.mediaDevices.getUserMedia({ audio: true })`.
- **Fix**:
  1. Click the extension icon and allow microphone access when prompted.
  2. If you previously dismissed or blocked the prompt, open `chrome://settings/content/microphone` (or click the **Open Settings** button in the extension error banner) and allow microphone access for the extension.

### Missing Database Environment Variables on Startup

- **Symptom**: `uvicorn app.main:app` fails immediately on startup with a SQLAlchemy or `psycopg2` connection error.
- **Cause**: `Backend/app/database.py` constructs the PostgreSQL connection string from `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, and `DB_NAME`, and `Backend/app/main.py` calls `Base.metadata.create_all(bind=engine)` at startup. If `Backend/.env` is missing or any required variable is unset, the database connection fails before the server starts listening.
- **Fix**:
  1. Verify that `Backend/.env` exists and defines `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, and `DB_NAME` with valid Supabase credentials.
  2. On Render, confirm all five database variables are set in the service's **Environment** tab.

## License

This project is licensed under the MIT License.

## Author

Shubham Vatsa ([SVatsa12](https://github.com/SVatsa12))
