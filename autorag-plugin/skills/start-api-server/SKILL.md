---
description: Launch AutoRAG as a FastAPI REST server with endpoints for run, retrieve, and stream.
---

## start-api-server

Launch AutoRAG as a production-ready FastAPI REST server.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `trial_dir` | string | ❌* | — | Path to completed trial directory |
| `config_path` | string | ❌* | — | Path to best_config YAML file |
| `host` | string | ❌ | `0.0.0.0` | Host address |
| `port` | integer | ❌ | 8000 | Port number |
| `project_dir` | string | ❌ | — | Project directory (needed with `config_path`) |
| `remote` | boolean | ❌ | false | Enable remote/public access mode |

*One of `trial_dir` or `config_path` is required.

### Instructions

1. Ask which source to use: `trial_dir` or `config_path`.
2. Start the server:

**Using trial directory:**
```bash
autorag run_api --trial_dir <trial_dir> --host <host> --port <port>
```

**Using config file:**
```bash
autorag run_api \
  --config_path <config_path> \
  --project_dir <project_dir> \
  --host <host> --port <port>
```

Or via Python API:
```python
from autorag.deploy.api import ApiRunner
import nest_asyncio

runner = ApiRunner.from_trial_folder("<trial_dir>")
# OR: runner = ApiRunner.from_yaml("<config_path>", project_dir="<project_dir>")

nest_asyncio.apply()
runner.run_api_server(host="<host>", port=<port>, remote=<remote>)
```

3. Report the server URL and available endpoints.

### Available endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/run` | Full RAG pipeline (retrieve + generate) |
| POST | `/v1/retrieve` | Retrieve relevant passages only |
| POST | `/v1/stream` | Stream generated answer |

### Example request

```bash
curl -X POST http://localhost:8000/v1/run \
  -H "Content-Type: application/json" \
  -d '{"query": "What is AutoRAG?"}'
```

### Example response

```json
{
  "result": "AutoRAG is an automated RAG pipeline optimization tool...",
  "retrieved_passage": [
    {
      "content": "AutoRAG is...",
      "doc_id": "abc123",
      "path": "/data/doc.pdf",
      "score": 0.92
    }
  ]
}
```

### Notes

- Use `&` or a process manager to run in background
- Set `remote=true` to enable external network access
