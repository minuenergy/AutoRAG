---
description: Resume an interrupted or failed AutoRAG evaluation trial from where it stopped. Preserves already-computed results and re-runs only unfinished nodes.
---

## restart-evaluation

Resume an interrupted AutoRAG evaluation trial without losing already-computed results.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `trial_path` | string | ✅ | Path to the trial directory to resume, e.g. `./project/0` |

### Instructions

1. Ask for `trial_path` if not provided.
2. Run restart:

```bash
autorag restart_evaluate --trial_path <trial_path>
```

Or via Python API:

```python
import pathlib
from autorag.evaluator import Evaluator

trial_path = "<trial_path>"
project_dir = str(pathlib.PurePath(trial_path).parent)
qa_data_path = f"{project_dir}/data/qa.parquet"
corpus_data_path = f"{project_dir}/data/corpus.parquet"

evaluator = Evaluator(qa_data_path, corpus_data_path, project_dir)
evaluator.restart_trial(trial_path)
```

3. Report which nodes were already completed and which will be re-run.

### How restart works

- AutoRAG checks which nodes have already completed (have results in `summary.csv`)
- Only **unfinished nodes** are re-evaluated
- Already computed results are preserved and reused
- QA and corpus data are loaded from `{project_dir}/data/` automatically

### When to use

- Evaluation was interrupted (power loss, Ctrl+C, network error)
- An API rate limit was hit during evaluation
- A specific module failed and was fixed

### Notes

- `trial_path` must point to the trial folder (e.g. `./my_project/0`), not the project folder
- `qa.parquet` and `corpus.parquet` must exist at `{project_dir}/data/`
