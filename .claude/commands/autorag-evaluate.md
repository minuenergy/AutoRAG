# AutoRAG: Evaluate Pipeline

Run a full AutoRAG RAG pipeline evaluation trial to find the optimal pipeline configuration.

## Usage
```
/autorag-evaluate $ARGUMENTS
```

Arguments:
- `config` - Path to the pipeline config YAML file (required)
- `qa_data_path` - Path to `qa.parquet` (required)
- `corpus_data_path` - Path to `corpus.parquet` (required)
- `project_dir` - Output directory for trial results (optional, defaults to current dir)
- `skip_validation` - Skip pre-evaluation validation: `true` | `false` (optional, default: false)

## What to do

1. Ask for any missing required arguments.
2. Warn the user that evaluation can take a long time depending on config complexity.
3. Optionally run validation first (unless `skip_validation` is true).
4. Run evaluation:

```bash
autorag evaluate \
  --config <config> \
  --qa_data_path <qa_data_path> \
  --corpus_data_path <corpus_data_path> \
  --project_dir <project_dir> \
  --skip_validation <skip_validation>
```

Or using the Python API:
```python
from autorag.evaluator import Evaluator

evaluator = Evaluator(
    qa_data_path="<qa_data_path>",
    corpus_data_path="<corpus_data_path>",
    project_dir="<project_dir>",  # omit if not provided
)
evaluator.start_trial("<config>", skip_validation=<skip_validation>)
```

5. Report the trial directory created (e.g., `project_dir/0/`, `project_dir/1/`, etc.)

## Output Structure
```
project_dir/
└── {trial_number}/          # e.g., 0/, 1/, 2/
    ├── retrieve_node/
    │   ├── bm25/
    │   │   ├── 0.parquet    # results per module+params combination
    │   │   └── summary.csv
    │   └── ...
    ├── generate_node/
    │   └── ...
    ├── summary.csv           # overall trial summary with metrics
    └── best_config.yaml      # auto-generated best config (after trial)
```

## Config Structure Example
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

## Notes
- Each node tries all specified modules and selects the best based on the strategy metric
- Results are stored in `project_dir/{trial_number}/`
- Use `autorag extract_best_config` after evaluation to get the optimal config
- Use `autorag dashboard` to visualize results
- If evaluation fails mid-way, use `autorag restart_evaluate` to continue
