---
description: Parse raw documents (PDF, CSV, HTML, JSON, Markdown, XML) into structured text using AutoRAG's Parser.
---

## parse-documents

Parse raw documents into structured text that can be used for RAG pipeline building.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `data_path_glob` | string | ✅ | — | Glob pattern for input files, e.g. `/data/*.pdf` |
| `project_dir` | string | ❌ | current dir | Output directory for results |
| `parse_method` | string | ❌ | auto | `pdfminer` \| `pdfplumber` \| `pypdf` \| `pymupdf` \| `csv` \| `json` \| `unstructuredmarkdown` \| `bshtml` |
| `all_files` | boolean | ❌ | false | Use one module for all file types |

### Instructions

1. Ask for `data_path_glob` if not provided.
2. Auto-generate a `parse_config.yaml` based on file extensions found in the glob if no YAML is specified.
3. Run the parser:

```python
from autorag.parser import Parser

parser = Parser(
    data_path_glob="<data_path_glob>",
    project_dir="<project_dir>",
)
parser.start_parsing(yaml_path="parse_config.yaml", all_files=False)
```

4. Report the output files and their schemas.

### parse_config.yaml — PDF example

```yaml
modules:
  - module_type: langchain_parse
    file_type: pdf
    parse_method: pdfminer
```

### parse_config.yaml — Multiple file types

```yaml
modules:
  - module_type: langchain_parse
    file_type: pdf
    parse_method: pdfminer
  - module_type: langchain_parse
    file_type: csv
    parse_method: csv
  - module_type: langchain_parse
    file_type: md
    parse_method: unstructuredmarkdown
  - module_type: langchain_parse
    file_type: html
    parse_method: bshtml
```

### Output schema — `parsed_result.parquet`

| Column | Type | Description |
|--------|------|-------------|
| `texts` | str | Parsed document content |
| `path` | str | Source file path |
| `page` | int | Page number (1-indexed for PDFs, -1 for others) |
| `last_modified_datetime` | datetime | File modification timestamp |

### Notes

- Requires `autorag` to be installed: `pip install autorag`
- For PDF with tables, consider `table_hybrid_parse` with `llamaparse`
- For OCR: `llamaparse`, `clova`, `upstagedocumentparse` (API keys needed)
