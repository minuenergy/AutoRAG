---
description: Split parsed documents into smaller passages using AutoRAG's Chunker. Supports Token, Sentence, SentenceWindow, Semantic, and RecursiveCharacter methods.
---

## chunk-documents

Split parsed documents into smaller passages (chunks) for RAG retrieval.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `parsed_data_path` | string | ✅ | — | Path to `parsed_result.parquet` from the parse step |
| `project_dir` | string | ❌ | current dir | Output directory for chunked results |
| `chunk_method` | string | ❌ | `Token` | See supported methods below |
| `chunk_size` | integer | ❌ | 1024 | Chunk size in tokens or characters |
| `chunk_overlap` | integer | ❌ | 24 | Overlap between consecutive chunks |
| `add_file_name` | string | ❌ | — | Prepend filename to each chunk: `en` \| `ko` \| `ja` |

### Supported chunk methods

**LlamaIndex (`llama_index_chunk`):**
`Token`, `Sentence`, `SentenceWindow` (+ `window_size`), `Semantic_llama_index` (+ `embed_model`), `SemanticDoubleMerging`, `SimpleFile`

**LangChain (`langchain_chunk`):**
`RecursiveCharacter`, `Character` (+ `separator`), `SentenceTransformersToken`

### Instructions

1. Ask for `parsed_data_path` if not provided.
2. Auto-generate `chunk_config.yaml` from the given parameters if no YAML is specified.
3. Run the chunker:

```python
from autorag.chunker import Chunker

chunker = Chunker.from_parquet(
    parsed_data_path="<parsed_data_path>",
    project_dir="<project_dir>",
)
chunker.start_chunking(yaml_path="chunk_config.yaml")
```

4. Report each output parquet file and the method used.

### chunk_config.yaml — Simple Token

```yaml
modules:
  - module_type: llama_index_chunk
    chunk_method: Token
    chunk_size: 1024
    chunk_overlap: 24
    add_file_name: en
```

### chunk_config.yaml — Multiple methods

```yaml
modules:
  - module_type: llama_index_chunk
    chunk_method: [Token, Sentence]
    chunk_size: [512, 1024]
    chunk_overlap: 24
    add_file_name: en
  - module_type: llama_index_chunk
    chunk_method: SentenceWindow
    window_size: 3
  - module_type: langchain_chunk
    chunk_method: recursivecharacter
    chunk_size: 512
    chunk_overlap: 50
```

### Output schema — `{N}.parquet`

| Column | Type | Description |
|--------|------|-------------|
| `doc_id` | str | Unique chunk ID (UUID) |
| `contents` | str | Chunk text content |
| `path` | str | Source file path |
| `start_end_idx` | Tuple[int, int] | Character indices in original text |
| `metadata` | Dict | page, last_modified_datetime, prev_id, next_id |

### Notes

- Each module+params combination produces a **separate** output parquet
- Use multiple methods to compare chunking strategies during evaluation
- `doc_id` is referenced in `qa.parquet` as retrieval ground truth
