# AutoRAG: Parse Documents

Parse raw documents (PDF, CSV, HTML, JSON, Markdown, XML, etc.) into structured text using AutoRAG.

## Usage
```
/autorag-parse $ARGUMENTS
```

Arguments (space-separated or as a description):
- `data_path_glob` - Glob pattern pointing to source files (e.g., `/data/*.pdf`)
- `project_dir` - Output directory for results (optional, defaults to current dir)
- `parse_method` - Parsing method: `pdfminer` | `pdfplumber` | `pypdf` | `pymupdf` | `pypdfium2` | `unstructuredpdf` | `csv` | `json` | `unstructuredmarkdown` | `bshtml` | `unstructuredxml` (optional)
- `all_files` - Use a single module for all file types: `true` | `false` (optional, default: false)

## What to do

When the user invokes this command:

1. Ask for any missing required arguments (`data_path_glob` is required).
2. If no `yaml_path` is provided, auto-generate a `parse_config.yaml` based on the file extensions found in `data_path_glob`.
3. Run the parser using the Python API:

```python
from autorag.parser import Parser

parser = Parser(
    data_path_glob="<data_path_glob>",
    project_dir="<project_dir>"  # omit if not provided
)
parser.start_parsing(
    yaml_path="<yaml_path>",
    all_files=<all_files>  # True or False
)
```

4. Report the output files generated:
   - `parsed_result.parquet` — combined parquet with all parsed documents
   - `<file_type>.parquet` — per file-type parquets
   - `summary.csv` — execution summary

## Auto-generated parse_config.yaml examples

**PDF only:**
```yaml
modules:
  - module_type: langchain_parse
    file_type: pdf
    parse_method: pdfminer
```

**Multiple file types:**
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
```

## Output Schema (parsed_result.parquet)
| Column | Type | Description |
|--------|------|-------------|
| `texts` | str | Parsed document content |
| `path` | str | Source file path |
| `page` | int | Page number (1-indexed for PDFs, -1 for others) |
| `last_modified_datetime` | datetime | File modification timestamp |

## Notes
- Requires `autorag` to be installed: `pip install autorag`
- For PDF with tables, consider `table_hybrid_parse` module with `llamaparse`
- For OCR/advanced: `llamaparse`, `clova`, `upstagedocumentparse` (need API keys)
