---
description: Validate an AutoRAG pipeline configuration YAML before running a full evaluation. Tests a small subset of data to verify modules and schemas are correct.
---

## validate-config

Validate an AutoRAG pipeline configuration YAML to catch errors before a costly full evaluation.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `config` | string | ✅ | Path to pipeline config YAML file |
| `qa_data_path` | string | ✅ | Path to `qa.parquet` |
| `corpus_data_path` | string | ✅ | Path to `corpus.parquet` |

### Instructions

1. Ask for any missing required arguments.
2. Run validation via CLI:

```bash
autorag validate \
  --config <config> \
  --qa_data_path <qa_data_path> \
  --corpus_data_path <corpus_data_path>
```

Or via Python API:

```python
from autorag.validator import Validator

validator = Validator(
    qa_data_path="<qa_data_path>",
    corpus_data_path="<corpus_data_path>",
)
validator.validate("<config>")
```

3. Report whether validation passed or failed.
4. If failed, explain the error and suggest how to fix the config.

### What validation checks

- Config YAML syntax is valid
- All referenced modules exist in AutoRAG's module registry
- Required parameters for each module are present
- Data files have the correct schema:
  - `qa.parquet` must have: `qid`, `query`, `retrieval_gt`, `generation_gt`
  - `corpus.parquet` must have: `doc_id`, `contents`, `path`, `start_end_idx`, `metadata`
- Module dependencies are satisfied

### Notes

- Always validate before running a full evaluation to catch issues early
- Validation runs **5 QA pairs** by default to verify end-to-end functionality
- Fix any reported errors before proceeding to `evaluate-pipeline`
