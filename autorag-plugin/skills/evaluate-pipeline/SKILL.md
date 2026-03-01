---
description: Run a full AutoRAG RAG pipeline evaluation trial. Tests all specified modules and selects the best-performing combination per node.
---

## evaluate-pipeline

Run a complete AutoRAG evaluation trial to find the optimal RAG pipeline configuration.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `config` | string | ✅ | — | Path to pipeline config YAML file |
| `qa_data_path` | string | ✅ | — | Path to `qa.parquet` |
| `corpus_data_path` | string | ✅ | — | Path to `corpus.parquet` |
| `project_dir` | string | ❌ | current dir | Output directory for trial results |
| `skip_validation` | boolean | ❌ | false | Skip pre-evaluation validation |

### Instructions

1. Ask for any missing required arguments.
2. Warn the user that evaluation can take a long time depending on config complexity.
3. Run validation first unless `skip_validation` is true.
4. Run evaluation:

```bash
autorag evaluate \
  --config <config> \
  --qa_data_path <qa_data_path> \
  --corpus_data_path <corpus_data_path> \
  --project_dir <project_dir>
```

Or via Python API:

```python
from autorag.evaluator import Evaluator

evaluator = Evaluator(
    qa_data_path="<qa_data_path>",
    corpus_data_path="<corpus_data_path>",
    project_dir="<project_dir>",
)
evaluator.start_trial("<config>", skip_validation=False)
```

5. Report the trial directory created (e.g., `project_dir/0/`).

### Output structure

```
project_dir/
└── {trial_number}/
    ├── {node_type}/
    │   ├── 0.parquet       # results per module+params combination
    │   └── summary.csv
    └── summary.csv         # overall trial summary
```

### Config example

```yaml
node_lines:
  - node_line_name: retrieve_node_line
    nodes:
      - node_type: retrieval
        strategy:
          metrics: [recall, precision, f1]
          speed_threshold: 10
        top_k: 5
        modules:
          - module_type: bm25
          - module_type: vectordb
            vectordb: chroma
          - module_type: hybrid_rrf
            rrf_k: [3, 10]

  - node_line_name: post_retrieve_node_line
    nodes:
      - node_type: prompt_maker
        strategy:
          metrics:
            - metric_name: meteor
        modules:
          - module_type: fstring
            prompt: "Answer based on context:\n\n{retrieved_contents}\n\nQuestion: {query}\n\nAnswer:"
      - node_type: generator
        strategy:
          metrics: [bleu, rouge]
        modules:
          - module_type: openai_llm
            llm: gpt-4o-mini
            batch: 16
```

### Notes

- Each node tests all specified modules and selects the best by the strategy metric
- Parameters in lists (`rrf_k: [3, 10]`) each run as separate combinations
- Use `inspect-trial-results` or `view-dashboard` to analyze results
- Use `extract-best-config` to get the final optimal config
- If interrupted, use `restart-evaluation` to resume
