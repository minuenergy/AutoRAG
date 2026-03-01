---
description: Extract the optimal pipeline configuration from a completed AutoRAG evaluation trial. Selects the best-performing module and parameters for each node.
---

## extract-best-config

Extract the best-performing pipeline configuration from a completed evaluation trial.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `trial_path` | string | ✅ | — | Path to the completed trial directory, e.g. `./project/0` |
| `output_path` | string | ❌ | `{trial_path}/best_config.yaml` | Path to save the best config YAML |

### Instructions

1. Ask for `trial_path` if not provided.
2. Run extraction:

```bash
autorag extract_best_config \
  --trial_path <trial_path> \
  --output_path <output_path>
```

Or via Python API:

```python
from autorag.deploy import extract_best_config

extract_best_config(
    trial_path="<trial_path>",
    output_path="<output_path>",
)
```

3. Display the resulting YAML content.
4. Explain each selected module and its metric score.

### Example output (best_config.yaml)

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

### Next steps

- Use `start-api-server` to deploy as a REST API
- Use `start-web-ui` to deploy as a Streamlit web app
- Use `run-query` to test individual queries

### Notes

- Trial must be **fully completed** before extracting best config
- If `output_path` is omitted, config is saved to `{trial_path}/best_config.yaml`
