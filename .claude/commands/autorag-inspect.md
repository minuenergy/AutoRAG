# AutoRAG: Inspect Trial Results

Inspect and summarize the results of a completed (or in-progress) AutoRAG evaluation trial.

## Usage
```
/autorag-inspect $ARGUMENTS
```

Arguments:
- `trial_path` - Path to the trial directory to inspect (required, e.g., `./project/0`)

## What to do

1. Ask for `trial_path` if not provided.
2. Read and summarize the trial results:

```python
import pandas as pd
import os

trial_path = "<trial_path>"

# Read overall trial summary
summary_path = os.path.join(trial_path, "summary.csv")
if os.path.exists(summary_path):
    summary_df = pd.read_csv(summary_path)
    print("=== Trial Summary ===")
    print(summary_df.to_string())

# Read per-node summaries
for node_dir in os.listdir(trial_path):
    node_path = os.path.join(trial_path, node_dir)
    node_summary = os.path.join(node_path, "summary.csv")
    if os.path.isdir(node_path) and os.path.exists(node_summary):
        df = pd.read_csv(node_summary)
        print(f"\n=== {node_dir} ===")
        print(df.to_string())
```

3. Display a formatted summary including:
   - Trial directory path and number
   - Completion status (how many nodes are done)
   - Per-node best module and its metric scores
   - Overall best pipeline configuration
   - Any errors or failures

## What to look for in results

**summary.csv columns:**
- `node_line_name` — name of the node line
- `node_type` — type of node (retrieval, reranker, generator, etc.)
- `best_module_filename` — the best-performing module's result file
- `best_module_name` — name of the best module
- `best_module_params` — parameters of the best module
- `best_metric_value` — score of the best module on the evaluation metric

**Per-node summary.csv columns:**
- `filename` — result parquet filename
- `module_name` — module identifier
- `module_params` — parameters used
- `execution_time` — how long this module took to run
- `{metric_name}` — one or more metric score columns

## Example output format

```
=== Trial Results: ./project/0 ===

Node: retrieval
  Best module: hybrid_rrf (rrf_k=10, vectordb=chroma)
  Recall: 0.87 | Precision: 0.72 | F1: 0.79

Node: reranker
  Best module: flag_embedding_reranker (model=BAAI/bge-reranker-large)
  Precision: 0.81 | Recall: 0.85

Node: generator
  Best module: openai_llm (llm=gpt-4o-mini)
  BLEU: 0.42 | ROUGE: 0.61

Overall best pipeline: hybrid_rrf → flag_embedding_reranker → openai_llm
Recommended next step: /autorag-best-config --trial_path ./project/0
```

## Notes
- Use `/autorag-dashboard` for a visual, browser-based view of the same data
- Incomplete trials will show partial results for completed nodes only
- Check for empty or missing `summary.csv` files to identify failed nodes
