# AutoRAG: Start API Server

Launch AutoRAG as a FastAPI REST server for production use.

## Usage
```
/autorag-api $ARGUMENTS
```

Arguments:
- `trial_dir` - Path to the completed trial directory (use this OR `config_path`)
- `config_path` - Path to a best_config YAML file (use this OR `trial_dir`)
- `host` - Host address (optional, default: `0.0.0.0`)
- `port` - Port number (optional, default: 8000)
- `project_dir` - Project directory (only needed with `config_path`, optional)
- `remote` - Enable remote mode for public access: `true` | `false` (optional, default: false)

## What to do

1. Ask whether the user wants to use `trial_dir` or `config_path` (one is required).
2. Start the API server:

**Using trial directory:**
```bash
autorag run_api \
  --trial_dir <trial_dir> \
  --host <host> \
  --port <port>
```

**Using config file:**
```bash
autorag run_api \
  --config_path <config_path> \
  --project_dir <project_dir> \
  --host <host> \
  --port <port>
```

Or Python API:
```python
from autorag.deploy.api import ApiRunner

# From trial folder
runner = ApiRunner.from_trial_folder("<trial_dir>")

# OR from config YAML
runner = ApiRunner.from_yaml("<config_path>", project_dir="<project_dir>")

runner.run_api_server(host="<host>", port=<port>, remote=<remote>)
```

3. Report the server URL and available endpoints.

## Available API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/v1/run` | Run full RAG pipeline (retrieve + generate) |
| POST | `/v1/retrieve` | Retrieve relevant passages only |
| POST | `/v1/stream` | Stream generated answer |

**Example request (`/v1/run`):**
```bash
curl -X POST http://localhost:8000/v1/run \
  -H "Content-Type: application/json" \
  -d '{"query": "What is AutoRAG?"}'
```

**Example response:**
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

## Notes
- The server runs in the foreground; use `&` or a process manager to run in background
- Set `remote=true` to enable access from external networks (uses ngrok-like tunneling)
- Default port 8000; change if conflicts occur
- Use `/autorag-best-config` first to extract the best config from a trial
