# AutoRAG: Validate Configuration

Validate an AutoRAG pipeline configuration YAML file before running evaluation.

## Usage
```
/autorag-validate $ARGUMENTS
```

Arguments:
- `config` - Path to the pipeline config YAML file (required)
- `qa_data_path` - Path to `qa.parquet` (required)
- `corpus_data_path` - Path to `corpus.parquet` (required)

## What to do

1. Ask for any missing required arguments.
2. Run validation:

```bash
autorag validate \
  --config <config> \
  --qa_data_path <qa_data_path> \
  --corpus_data_path <corpus_data_path>
```

Or using the Python API:
```python
from autorag.validator import Validator

validator = Validator(
    qa_data_path="<qa_data_path>",
    corpus_data_path="<corpus_data_path>",
)
validator.validate("<config>")
```

3. Report whether validation passed or failed.
4. If validation fails, explain the error and suggest how to fix the config.

## What validation checks

- Config YAML syntax is valid
- All referenced modules exist in AutoRAG's module registry
- Required parameters for each module are present
- Data files (`qa.parquet`, `corpus.parquet`) have the correct schema:
  - `qa.parquet`: must have `qid`, `query`, `retrieval_gt`, `generation_gt`
  - `corpus.parquet`: must have `doc_id`, `contents`, `path`, `start_end_idx`, `metadata`
- Module dependencies are satisfied (e.g., vectordb must be created before retrieval)

## Notes
- Always validate before running a full evaluation to catch issues early
- Validation runs a small subset (5 QA pairs by default) to verify end-to-end functionality
- Fix any reported errors before proceeding to `autorag evaluate`
