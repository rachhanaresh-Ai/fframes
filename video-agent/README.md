# Video Agent Backend

FastAPI orchestration service for the Professional AI Video Generator Agent.

## Quick start

```bash
cd video-agent/backend
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
uvicorn video_agent.main:app --reload
```

Open `http://127.0.0.1:8000/docs`.

## Runtime configuration

Copy `.env.example` to `.env` and configure the workspace path and optional renderer/FFmpeg executables. The API starts in planning/scaffold mode unless a renderer command is configured. It will not claim to generate an MP4 when no renderer is available.
