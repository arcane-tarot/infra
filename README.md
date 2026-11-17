# Tarot infrastructure

## Local stack with the OpenAI mock

The base Compose file defines published images and service wiring. The local
override builds all three applications from the sibling folders so unpublished
changes are included.

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml up --build
```

| Service | URL |
| --- | --- |
| Frontend | <http://localhost:5174> |
| Tarot backend | <http://localhost:8000> |
| OpenAI mock | <http://localhost:8080> |
| Mock API docs | <http://localhost:8080/docs> |

The backend uses `http://openai-mock:8080/v1` and the shared development token
`sk-mock-local`. A real OpenAI API key and a local `.env` file are not required.

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml ps
docker compose -f docker-compose.yml -f docker-compose.local.yml logs -f
docker compose -f docker-compose.yml -f docker-compose.local.yml down
```

See `../openai-mock-service/README.md` for API contracts, failure scenarios,
GitHub Actions, and Kubernetes deployment instructions.
