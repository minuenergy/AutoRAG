---
description: Launch the AutoRAG evaluation dashboard to visualize trial metrics and compare module performance in a browser.
---

## view-dashboard

Launch the AutoRAG evaluation results dashboard for visual metric comparison.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `trial_dir` | string | ✅ | — | Path to the trial directory |
| `port` | integer | ❌ | 7690 | Port for the dashboard server |

### Instructions

1. Ask for `trial_dir` if not provided.
2. Start the dashboard:

```bash
autorag dashboard --trial_dir <trial_dir> --port <port>
```

Or via Python API:

```python
from autorag import dashboard

dashboard.run("<trial_dir>", port=<port>)
```

3. Report the dashboard URL: `http://localhost:<port>`
4. Instruct the user to open it in a browser and press Ctrl+C to stop.

### Dashboard features

- **Node comparison**: Side-by-side metric comparison for all modules per node
- **Metric charts**: Bar charts and tables for each evaluation metric
- **Best module highlight**: Visually highlights the best-performing module
- **Summary view**: Overall trial summary

### Notes

- Default port is **7690**; use a different port if it's already occupied
- Press **Ctrl+C** to stop the dashboard
- The trial must have at least one completed node with a `summary.csv` to display data
