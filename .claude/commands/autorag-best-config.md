# AutoRAG: Extract Best Configuration

Extract the optimal pipeline configuration from a completed AutoRAG evaluation trial.

## Usage
```
/autorag-best-config $ARGUMENTS
```

Arguments:
- `trial_path` - Path to the completed trial directory (required, e.g., `./project/0`)
- `output_path` - Path to save the best config YAML file (optional, e.g., `./best_config.yaml`)

## What to do

1. Ask for `trial_path` if not provided.
2. Suggest `output_path` if not given (default: `{trial_path}/best_config.yaml`).
3. Run extraction:

```bash
autorag extract_best_config \
  --trial_path <trial_path> \
  --output_path <output_path>
```

Or using the Python API:
```python
from autorag.deploy import extract_best_config

extract_best_config(
    trial_path="<trial_path>",
    output_path="<output_path>",
)
```

4. Display the contents of the generated best config YAML.
5. Explain each selected module and why it was chosen (based on evaluation metrics).

## What gets extracted

- For each node, the module with the **highest evaluation metric score** is selected
- Parameters that achieved the best performance are included
- The output is a minimal, runnable config YAML

## Example output (best_config.yaml)
```yaml
node_lines:
  - node_line_name: retrieve_node_line
    nodes:
      - node_type: retrieval
        top_k: 5
        modules:
          - module_type: hybrid_rrf
            rrf_k: 10
            vectordb: chroma

  - node_line_name: post_retrieve_node_line
    nodes:
      - node_type: prompt_maker
        modules:
          - module_type: fstring
            prompt: "Answer based on context:\n\n{retrieved_contents}\n\nQuestion: {query}\n\nAnswer:"
      - node_type: generator
        modules:
          - module_type: openai_llm
            llm: gpt-4o-mini
            batch: 16
```

## Next steps after extracting best config

- Use `autorag run_api` to deploy as a REST API
- Use `autorag run_web` to deploy as a Streamlit web app
- Use `/autorag-query` to test individual queries

## Notes
- Trial must be fully completed before extracting best config
- If `output_path` is not provided, the config is saved to `{trial_path}/best_config.yaml`
