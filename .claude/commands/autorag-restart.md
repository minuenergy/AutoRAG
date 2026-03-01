# AutoRAG: Restart Evaluation

Resume an interrupted or failed AutoRAG evaluation trial from where it left off.

## Usage
```
/autorag-restart $ARGUMENTS
```

Arguments:
- `trial_path` - Path to the trial directory to restart (required, e.g., `./project/0`)

## What to do

1. Ask for `trial_path` if not provided.
2. Verify the trial directory exists and contains partial results.
3. Run restart:

```bash
autorag restart_evaluate --trial_path <trial_path>
```

Or using the Python API:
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

4. Report which nodes were already completed and which ones will be re-run.

## How restart works

- AutoRAG checks which nodes in the trial have already completed (have results in `summary.csv`)
- Only unfinished nodes are re-evaluated
- Already computed results are preserved and reused
- The QA and corpus data are loaded from `{project_dir}/data/` automatically

## When to use this

- Evaluation was interrupted (power loss, Ctrl+C, network error)
- An API rate limit was hit during evaluation
- A specific module failed and was fixed

## Notes
- `trial_path` should point to the trial folder (e.g., `./my_project/0`, not `./my_project`)
- The `qa.parquet` and `corpus.parquet` must exist at `{project_dir}/data/`
- If the config YAML is missing, restoration may fail — keep backups of your config
