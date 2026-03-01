---
description: Launch AutoRAG as an interactive Streamlit chat web application.
---

## start-web-ui

Launch AutoRAG as an interactive Streamlit web app for chat-based RAG interaction.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `trial_path` | string | ❌* | — | Path to completed trial directory |
| `yaml_path` | string | ❌* | — | Path to best_config YAML file |
| `project_dir` | string | ❌ | — | Project directory (needed with `yaml_path`) |

*One of `trial_path` or `yaml_path` is required.

### Instructions

1. Ask which source to use: `trial_path` or `yaml_path`.
2. Start the Streamlit app:

**Using trial path:**
```bash
autorag run_web --trial_path <trial_path>
```

**Using config YAML:**
```bash
autorag run_web --yaml_path <yaml_path> --project_dir <project_dir>
```

3. Report the Streamlit URL: `http://localhost:8501`

### Web UI features

- **Chat interface**: Enter queries and receive AI-generated answers
- **Source viewer**: See which passages were retrieved for each answer
- **History**: View conversation history within the session
- **Config display**: View the active pipeline configuration

### Notes

- Streamlit runs on port **8501** by default
- Requires `streamlit` to be installed: `pip install streamlit`
- Press **Ctrl+C** to stop the web server
