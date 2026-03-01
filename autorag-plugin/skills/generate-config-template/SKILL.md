---
description: Generate an AutoRAG pipeline configuration YAML template. Choose simple (retrieval+generation), compact (+reranking), or full (all node types) presets.
---

## generate-config-template

Generate an AutoRAG pipeline configuration YAML template based on requirements.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `preset` | string | ❌ | `simple` | `simple` \| `compact` \| `full` |
| `vectordb` | string | ❌ | `chroma` | `chroma` \| `pinecone` \| `weaviate` \| `qdrant` \| `milvus` |
| `llm_provider` | string | ❌ | `openai` | `openai` \| `anthropic` \| `huggingface` |
| `llm_model` | string | ❌ | `gpt-4o-mini` | Model name, e.g. `gpt-4o-mini` |
| `output_path` | string | ❌ | — | Where to save the config file |

### Instructions

1. Ask for the preset and LLM preference if not provided.
2. Generate the YAML template below based on the preset.
3. Save to `output_path` if specified, otherwise display the YAML.
4. Explain each section after generating.
5. Suggest running `validate-config` next.

### Preset: simple (retrieval + generation)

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

  - node_line_name: post_retrieve_node_line
    nodes:
      - node_type: prompt_maker
        strategy:
          metrics:
            - metric_name: meteor
        modules:
          - module_type: fstring
            prompt: "Answer the following question based on the context.\n\nContext:\n{retrieved_contents}\n\nQuestion: {query}\n\nAnswer:"
      - node_type: generator
        strategy:
          metrics: [bleu, rouge]
        modules:
          - module_type: openai_llm
            llm: gpt-4o-mini
            batch: 16
```

### Preset: compact (retrieval + reranking + generation)

```yaml
node_lines:
  - node_line_name: retrieve_node_line
    nodes:
      - node_type: retrieval
        strategy:
          metrics: [recall, f1]
        top_k: 10
        modules:
          - module_type: hybrid_rrf
            rrf_k: [3, 10]
            vectordb: chroma
      - node_type: reranker
        strategy:
          metrics: [precision, recall]
          speed_threshold: 5
        top_k: 5
        modules:
          - module_type: sentence_transformer_reranker
            model: cross-encoder/ms-marco-MiniLM-L-2-v2
          - module_type: flag_embedding_reranker
            model: BAAI/bge-reranker-large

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

### Preset: full (all node types)

```yaml
node_lines:
  - node_line_name: retrieve_node_line
    nodes:
      - node_type: query_expansion
        strategy:
          metrics: [retrieval_f1, retrieval_recall]
        modules:
          - module_type: pass_query_expansion
          - module_type: query_decompose
            llm: openai
            model: gpt-4o-mini
          - module_type: hyde
            llm: openai
            model: gpt-4o-mini
      - node_type: retrieval
        strategy:
          metrics: [recall, f1]
        top_k: 10
        modules:
          - module_type: bm25
          - module_type: vectordb
            vectordb: chroma
          - module_type: hybrid_rrf
            rrf_k: [3, 10]
            vectordb: chroma
      - node_type: passage_filter
        strategy:
          metrics: [retrieval_recall]
        modules:
          - module_type: pass_passage_filter
          - module_type: similarity_threshold_cutoff
            threshold: 0.85
      - node_type: passage_reranker
        strategy:
          metrics: [precision, recall]
        top_k: 5
        modules:
          - module_type: pass_reranker
          - module_type: sentence_transformer_reranker
            model: cross-encoder/ms-marco-MiniLM-L-2-v2

  - node_line_name: post_retrieve_node_line
    nodes:
      - node_type: prompt_maker
        strategy:
          metrics:
            - metric_name: meteor
        modules:
          - module_type: fstring
            prompt: "Answer the following question based on the given context.\n\nContext:\n{retrieved_contents}\n\nQuestion: {query}\n\nAnswer:"
      - node_type: generator
        strategy:
          metrics: [bleu, rouge]
        modules:
          - module_type: openai_llm
            llm: gpt-4o-mini
            batch: 16
```

### Notes

- Parameters in lists (e.g. `rrf_k: [3, 10]`) each run as **separate combinations**
- `pass_*` modules allow AutoRAG to optionally skip a node (useful for ablation)
- Save the config, then run `validate-config` before `evaluate-pipeline`
