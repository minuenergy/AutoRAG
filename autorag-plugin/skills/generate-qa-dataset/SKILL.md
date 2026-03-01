---
description: Generate a QA (Question-Answer) dataset from a chunked corpus using an LLM. Produces qa.parquet and corpus.parquet for AutoRAG evaluation.
---

## generate-qa-dataset

Generate a QA dataset from a chunked corpus to evaluate RAG pipelines.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `corpus_parquet_path` | string | ✅ | — | Path to the chunked corpus parquet |
| `output_dir` | string | ✅ | — | Directory to save `qa.parquet` and `corpus.parquet` |
| `llm_provider` | string | ❌ | `openai` | `openai` \| `anthropic` \| `huggingface` |
| `model` | string | ❌ | `gpt-4o-mini` | Model name, e.g. `gpt-4o-mini`, `claude-3-5-haiku-20241022` |
| `num_questions` | integer | ❌ | all passages | Number of QA pairs to generate |
| `batch_size` | integer | ❌ | 32 | Batch size for async LLM API calls |

### Instructions

1. Ask for `corpus_parquet_path` and `output_dir` if not provided.
2. Remind the user to set the appropriate API key (`OPENAI_API_KEY` or `ANTHROPIC_API_KEY`).
3. Generate the QA dataset:

```python
import pandas as pd
from autorag.data.qa.schema import Corpus
from autorag.data.qa.sample import random_single_hop
from autorag.data.qa.query.openai_gen_query import query_gen_openai
from openai import AsyncOpenAI

corpus_df = pd.read_parquet("<corpus_parquet_path>")
corpus = Corpus(corpus_df)

# Sample passages
qa = corpus.sample(random_single_hop, n=<num_questions>)

# Generate questions (async)
client = AsyncOpenAI()
qa = await qa.batch_apply(
    query_gen_openai,
    client=client,
    model="<model>",
    batch_size=<batch_size>,
)

# Save
qa.to_parquet(
    qa_save_path="<output_dir>/qa.parquet",
    corpus_save_path="<output_dir>/corpus.parquet",
)
```

4. Report the generated files and record counts.

### Output schemas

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
| `start_end_idx` | Tuple[int, int] | Character indices |
| `metadata` | Dict | page, last_modified_datetime, etc. |

### Notes

- Set `OPENAI_API_KEY` for OpenAI or `ANTHROPIC_API_KEY` for Anthropic
- These `qa.parquet` and `corpus.parquet` are the **required inputs** for `evaluate-pipeline`
- Apply QA filtering (`autorag.data.qa.filter`) to remove unanswerable questions
