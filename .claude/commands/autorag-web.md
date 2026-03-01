# AutoRAG: Start Web UI

Launch AutoRAG as an interactive Streamlit web application for chat-based RAG interaction.

## Usage
```
/autorag-web $ARGUMENTS
```

Arguments:
- `trial_path` - Path to the completed trial directory (use this OR `yaml_path`)
- `yaml_path` - Path to a best_config YAML file (use this OR `trial_path`)
- `project_dir` - Project directory (only needed with `yaml_path`, optional)

## What to do

1. Ask whether the user wants to use `trial_path` or `yaml_path` (one is required).
2. Start the Streamlit web app:

**Using trial path:**
```bash
autorag run_web --trial_path <trial_path>
```

**Using config YAML:**
```bash
autorag run_web \
  --yaml_path <yaml_path> \
  --project_dir <project_dir>
```

Or Python subprocess equivalent:
```python
import subprocess
subprocess.run(["autorag", "run_web", "--trial_path", "<trial_path>"])
```

3. Report the Streamlit URL: `http://localhost:8501`

## Web UI Features

- **Chat interface**: Enter queries and receive AI-generated answers
- **Source viewer**: See which passages were retrieved for each answer
- **History**: View conversation history within the session
- **Config display**: View the active pipeline configuration

## Notes
- The Streamlit app runs on port 8501 by default
- Open `http://localhost:8501` in a browser after starting
- Press Ctrl+C to stop the web server
- Requires `streamlit` to be installed: `pip install streamlit`
- The web UI uses the best pipeline found in the trial (or specified config)
