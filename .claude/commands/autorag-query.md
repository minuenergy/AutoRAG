# AutoRAG: Run Single Query

Execute a single query through an AutoRAG pipeline and return the answer with retrieved passages.

## Usage
```
/autorag-query $ARGUMENTS
```

Arguments:
- `trial_path` - Path to the completed trial directory (required)
- `query` - The question to ask the pipeline (required)
- `result_column` - Column name of the final output to return (optional, default: `generated_texts`)

## What to do

1. Ask for `trial_path` and `query` if not provided.
2. Run the query using the Runner API:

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
   - The generated answer
   - Retrieved passages (doc_id, content, score, source path)
   - Pipeline execution time

## Example

```python
from autorag.deploy import Runner

runner = Runner.from_trial_folder("./my_project/0")
result = runner.run("What is the capital of France?")
# result: "The capital of France is Paris."
```

## Notes
- `trial_path` must point to a fully completed trial folder (e.g., `./project/0`)
- The `result_column` depends on the last node in the pipeline:
  - For pipelines with a generator node: `generated_texts`
  - For retrieval-only pipelines: `retrieved_contents`
- Use this to quickly test the pipeline before deploying with `/autorag-api` or `/autorag-web`
- For batch evaluation, use `autorag evaluate` instead
