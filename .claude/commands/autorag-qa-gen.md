# AutoRAG: Generate QA Dataset

Generate a QA (Question-Answer) dataset from a corpus for evaluating RAG pipelines.

## Usage
```
/autorag-qa-gen $ARGUMENTS
```

Arguments:
- `corpus_parquet_path` - Path to chunked corpus parquet (required)
- `output_dir` - Directory to save `qa.parquet` and `corpus.parquet` (required)
- `llm_provider` - LLM for QA generation: `openai` | `anthropic` | `huggingface` (optional, default: `openai`)
- `model` - Model name (optional, e.g., `gpt-4o-mini`, `claude-3-5-haiku-20241022`)
- `num_questions` - Number of QA pairs to generate (optional, default: all passages)
- `batch_size` - Batch size for API calls (optional, default: 32)

## What to do

1. Ask for `corpus_parquet_path` and `output_dir` if not provided.
2. Explain what QA generation does: samples passages from corpus, generates questions using an LLM, and optionally generates reference answers.
3. Generate a Python script based on the user's requirements and run it:

```python
import asyncio
import pandas as pd
from autorag.data.qa.schema import Raw, Corpus, QA
from autorag.data.qa.query.openai_gen_query import query_gen_openai
from autorag.data.qa.generation_gt.openai_gen_gt import (
    make_concise_answer,
    make_qa_with_existing_qa_openai,
)

# Load corpus
corpus_df = pd.read_parquet("<corpus_parquet_path>")
corpus = Corpus(corpus_df)

# Sample passages for QA generation
from autorag.data.qa.sample import random_single_hop

qa = corpus.sample(random_single_hop, n=<num_questions>)

# Generate questions
qa = await qa.batch_apply(
    query_gen_openai,
    client=openai_client,
    model="<model>",
    prompt="Generate a question based on the following passage.",
    batch_size=<batch_size>,
)

# Generate answers (optional)
qa = await qa.batch_apply(
    make_concise_answer,
    client=openai_client,
    model="<model>",
    batch_size=<batch_size>,
)

# Save
qa.to_parquet(
    qa_save_path="<output_dir>/qa.parquet",
    corpus_save_path="<output_dir>/corpus.parquet",
)
```

4. Report the generated files and their schemas.

## Output Schemas

**qa.parquet:**
| Column | Type | Description |
|--------|------|-------------|
| `qid` | str | Unique question ID (UUID) |
| `query` | str | Question text |
| `retrieval_gt` | List[List[str]] | Retrieval ground truth (doc_ids) |
| `generation_gt` | str or List[str] | Expected answer(s) |

**corpus.parquet:**
| Column | Type | Description |
|--------|------|-------------|
| `doc_id` | str | Unique document chunk ID (UUID) |
| `contents` | str | Chunk text content |
| `path` | str | Source file path |
| `start_end_idx` | Tuple[int, int] | Character indices in original |
| `metadata` | Dict | page, last_modified_datetime, etc. |

## Notes
- Set `OPENAI_API_KEY` environment variable for OpenAI
- Set `ANTHROPIC_API_KEY` environment variable for Anthropic
- The generated `qa.parquet` and `corpus.parquet` are the inputs for `autorag evaluate`
- QA filtering (remove unanswerable questions) can be applied with `autorag.data.qa.filter`
