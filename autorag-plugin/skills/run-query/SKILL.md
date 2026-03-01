---
description: Execute a single query through an AutoRAG pipeline and return the generated answer with retrieved passages.
---

## run-query

Run a single query through an AutoRAG pipeline for quick testing.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `trial_path` | string | ✅ | — | Path to the completed trial directory |
| `query` | string | ✅ | — | The question to ask the pipeline |
| `result_column` | string | ❌ | `generated_texts` | `generated_texts` \| `retrieved_contents` |

### Instructions

1. Ask for `trial_path` and `query` if not provided.
2. Run the query:

```python
from autorag.deploy import Runner

runner = Runner.from_trial_folder("<trial_path>")
result = runner.run(
    query="<query>",
    result_column="<result_column>",
)
print(result)
```

3. Display:
   - Generated answer
   - Retrieved passages (doc_id, score, path, content snippet)
   - Execution time

### Example

```python
from autorag.deploy import Runner

runner = Runner.from_trial_folder("./my_project/0")
result = runner.run("What is the capital of France?")
# result: "The capital of France is Paris."
```

### Notes

- `trial_path` must point to a **fully completed** trial folder (e.g. `./project/0`)
- `result_column` depends on the last node in the pipeline:
  - Generator node present → `generated_texts`
  - Retrieval-only pipeline → `retrieved_contents`
- For batch evaluation, use `evaluate-pipeline` instead
- For production serving, use `start-api-server` or `start-web-ui`
