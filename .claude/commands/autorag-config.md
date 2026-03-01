# AutoRAG: Generate Config Template

Generate an AutoRAG pipeline configuration YAML template based on user requirements.

## Usage
```
/autorag-config $ARGUMENTS
```

Arguments:
- `preset` - Template complexity: `simple` | `compact` | `full` (optional, default: `simple`)
- `vectordb` - Vector database: `chroma` | `pinecone` | `weaviate` | `qdrant` | `milvus` (optional, default: `chroma`)
- `llm_provider` - LLM provider: `openai` | `anthropic` | `huggingface` (optional, default: `openai`)
- `llm_model` - Specific model name (optional, e.g., `gpt-4o-mini`, `claude-3-5-haiku-20241022`)
- `output_path` - Where to save the config file (optional)

## What to do

1. Ask what the user needs: preset complexity, preferred VectorDB, LLM provider.
2. Generate an appropriate YAML config template.
3. Save to `output_path` if specified, otherwise display the YAML content.
4. Explain each section of the config.

## Template: Simple (retrieval + generation)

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

## Template: Compact (retrieval + reranking + generation)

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
          - module_type: colbert_reranker
            model: colbert-ir/colbertv2.0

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

## Template: Full (all node types)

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

## Notes
- Save the generated config, then run `/autorag-validate` before `/autorag-evaluate`
- Parameters in lists (e.g., `rrf_k: [3, 10]`) will each be tested as separate combinations
- `pass_*` modules allow the AutoRAG to "skip" a node (useful for ablation)
- Refer to AutoRAG docs for full module list and parameters
