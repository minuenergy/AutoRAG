---
description: Read and summarize AutoRAG trial results. Shows per-node best modules, metric scores, and overall pipeline recommendation.
---

## inspect-trial-results

Inspect and summarize a completed (or in-progress) AutoRAG evaluation trial.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `trial_path` | string | ✅ | Path to the trial directory, e.g. `./project/0` |

### Instructions

1. Ask for `trial_path` if not provided.
2. Read and summarize:

```python
import pandas as pd
import os

trial_path = "<trial_path>"

# Overall summary
summary_path = os.path.join(trial_path, "summary.csv")
if os.path.exists(summary_path):
    df = pd.read_csv(summary_path)
    print("=== Trial Summary ===")
    print(df.to_string())

# Per-node summaries
for node_dir in sorted(os.listdir(trial_path)):
    node_path = os.path.join(trial_path, node_dir)
    node_summary = os.path.join(node_path, "summary.csv")
    if os.path.isdir(node_path) and os.path.exists(node_summary):
        df = pd.read_csv(node_summary)
        print(f"\n=== {node_dir} ===")
        print(df.to_string())
```

3. Display a formatted report including:
   - Per-node best module and metric scores
   - Overall best pipeline recommendation
   - Any errors or failures

### summary.csv columns

| Column | Description |
|--------|-------------|
| `node_line_name` | Name of the node line |
| `node_type` | Type of node (retrieval, reranker, generator, etc.) |
| `best_module_filename` | Best-performing module's result file |
| `best_module_name` | Name of the best module |
| `best_module_params` | Parameters of the best module |
| `best_metric_value` | Score on the evaluation metric |

### Example output format

```
=== Trial: ./project/0 ===

Node: retrieval
  Best: hybrid_rrf (rrf_k=10, vectordb=chroma)
  Recall: 0.87 | Precision: 0.72 | F1: 0.79

Node: generator
  Best: openai_llm (llm=gpt-4o-mini)
  BLEU: 0.42 | ROUGE: 0.61

Recommended next step: extract-best-config
```

### Notes

- Use `view-dashboard` for a visual, browser-based view
- Incomplete trials show partial results for completed nodes only
