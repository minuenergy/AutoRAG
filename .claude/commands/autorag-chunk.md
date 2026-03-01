# AutoRAG: Chunk Documents

Split parsed documents into smaller passages (chunks) using AutoRAG's chunking pipeline.

## Usage
```
/autorag-chunk $ARGUMENTS
```

Arguments:
- `parsed_data_path` - Path to `parsed_result.parquet` from the parse step (required)
- `project_dir` - Output directory for chunked results (optional, defaults to current dir)
- `chunk_method` - Chunking method (optional, default: `Token`)
- `chunk_size` - Chunk size in tokens (optional, default: 1024)
- `chunk_overlap` - Overlap between chunks in tokens (optional, default: 24)
- `add_file_name` - Prepend filename to chunk: `en` | `ko` | `ja` (optional)

## Supported Chunk Methods

**LlamaIndex (`llama_index_chunk`):**
- `Token` — token-based splitting
- `Sentence` — sentence-based splitting
- `SentenceWindow` — sliding window over sentences (`window_size` param)
- `Semantic_llama_index` — semantic clustering (requires `embed_model`)
- `SemanticDoubleMerging` — semantic double merging
- `SimpleFile` — one chunk per file

**LangChain (`langchain_chunk`):**
- `RecursiveCharacter` — recursive character splitting
- `Character` — simple character splitting (`separator` param)
- `SentenceTransformersToken` — token-based with sentence transformers

## What to do

1. Ask for `parsed_data_path` if not provided.
2. If no `yaml_path` is given, auto-generate a `chunk_config.yaml`.
3. Run the chunker:

```python
from autorag.chunker import Chunker

chunker = Chunker.from_parquet(
    parsed_data_path="<parsed_data_path>",
    project_dir="<project_dir>"  # omit if not provided
)
chunker.start_chunking(yaml_path="<yaml_path>")
```

4. Report output files: `0.parquet`, `1.parquet`, ..., `summary.csv`

## Auto-generated chunk_config.yaml examples

**Simple Token chunking:**
```yaml
modules:
  - module_type: llama_index_chunk
    chunk_method: Token
    chunk_size: 1024
    chunk_overlap: 24
    add_file_name: en
```

**Multiple methods (creates separate output files per method):**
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
    add_file_name: en
  - module_type: langchain_chunk
    chunk_method: recursivecharacter
    chunk_size: 512
    chunk_overlap: 50
```

## Output Schema ({N}.parquet)
| Column | Type | Description |
|--------|------|-------------|
| `doc_id` | str | Unique chunk ID (UUID) |
| `contents` | str | Chunk text content |
| `path` | str | Source file path |
| `start_end_idx` | Tuple[int, int] | Character indices in original text |
| `metadata` | Dict | page, last_modified_datetime, prev_id, next_id |

## Notes
- Each module+params combination produces a separate output parquet file
- Use multiple methods to compare chunking strategies during evaluation
- The `doc_id` field is referenced in `qa.parquet` as retrieval ground truth
