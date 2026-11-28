# sample-api

Minimal FastAPI app.

## Local

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Open http://localhost:8000 and http://localhost:8000/health.

The app listens on `0.0.0.0` and `$PORT` (default `8000`).

## Docker

```bash
docker build -t sample-api .
docker run --rm -p 8000:8000 sample-api
```
