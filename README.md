# HNG Stage 1 API

A minimal REST API built with Python/FastAPI.

## Run locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install fastapi uvicorn
uvicorn main:app --host 127.0.0.1 --port 8000
```

## Endpoints

| Endpoint | Method | Response |
|----------|--------|----------|
| `/` | GET | `{"message": "API is running"}` |
| `/health` | GET | `{"message": "healthy"}` |
| `/me` | GET | `{"name": "Mustapha Agboola", "email": "mustaphaagboola1@gmail.com", "github": "https://github.com/mustaphaagboola"}` |

## Live URL

https://mustyagboola.duckdns.org
