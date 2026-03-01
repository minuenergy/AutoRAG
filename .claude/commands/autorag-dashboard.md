# AutoRAG: View Evaluation Dashboard

Launch the AutoRAG evaluation results dashboard to visualize trial metrics and compare modules.

## Usage
```
/autorag-dashboard $ARGUMENTS
```

Arguments:
- `trial_dir` - Path to the trial directory to visualize (required)
- `port` - Port number for the dashboard server (optional, default: 7690)

## What to do

1. Ask for `trial_dir` if not provided.
2. Start the dashboard:

```bash
autorag dashboard \
  --trial_dir <trial_dir> \
  --port <port>
```

Or using the Python API:
```python
from autorag import dashboard

dashboard.run("<trial_dir>", port=<port>)
```

3. Report the dashboard URL: `http://localhost:<port>`
4. Let the user know the dashboard is running and how to stop it (Ctrl+C).

## Dashboard features

- **Node comparison**: Side-by-side metric comparison for all modules in each node
- **Metric charts**: Bar charts and tables for each evaluation metric
- **Best module highlight**: Visually highlights the best-performing module per node
- **Summary view**: Overall trial summary with selected best modules

## Notes
- The dashboard runs as a web server; open `http://localhost:<port>` in a browser
- Default port is 7690; use a different port if it's already in use
- Press Ctrl+C in the terminal to stop the dashboard
- The trial must have at least one completed node with a `summary.csv` to display data
