---
name: document-ai-ocr-directory
description: Pure-stdlib curated directory and CLI for Document AI and OCR tools across OCR engines, PDF-to-Markdown/JSON document parsers, layout and table extractors, and managed Document AI APIs.
---

# document-ai-ocr-directory

Use this skill to list, filter, search, export, and regenerate the curated directory of OCR engines, structured document parsers, layout/table extractors, and managed Document AI services (`doc-dir` / `python3 main.py`).

## Guarantees and Scope

- Pure Python 3.10+ standard library runtime (`argparse`, `csv`, `dataclasses`, `enum`, `json`, `pathlib`): zero third-party runtime dependencies and zero network calls.
- Schema-validated catalog (`data.py`): every `Tool` record captures `name`, `org`, `category` (`ocr_engine`, `doc_parser`, `layout_table`, `managed_api`), verified `license`, `open_source`, `note`, `repo` / `homepage`, and `tags`.
- Deterministic `README.md` generation (`report.py` via `python3 main.py generate`) verified in CI via `git diff --exit-code README.md`.

## Deterministic CLI Workflow

```bash
# 1. List all Document AI and OCR tools or filter open-source / category subsets
python3 main.py list
python3 main.py list --open-source
python3 main.py list --category layout_table
python3 main.py list --category doc_parser

# 2. Search across names, organizations, formats, and tags
python3 main.py search tables
python3 main.py search markdown
python3 main.py stats

# 3. Export machine-readable JSON or CSV
python3 main.py export --format json
python3 main.py export --format csv > /tmp/document_ai.csv

# 4. Regenerate README.md after updating data.py or report.py and run tests
python3 main.py generate
PYTHONPATH=. python3 -m pytest -q
```

## Continuous `0-100` Analog Confidence Integration

When ingesting OCR output, parsed Markdown/GFM tables (`mdextract`), and bi-temporal CSV/HTML records into an **Analog `0-100` Org Brain** (`org-brain-generator` `v0.8.0`), score extracted entities, table cells, and claims across continuous `0-100%` (`0-100`) Analog Confidence, Signal Strength, Freshness, and Contention levels calibrated around **`70%` (`70/100`) Default Usable Confidence** (`default_usable_confidence_0_100 = 70`), retaining sub-`70%` noisy OCR extractions in the manifold with their exact `0-100` score.

## Reference Files

- Generated catalog overview: [README.md](README.md)
- LLM discovery index: [llms.txt](llms.txt)
- Curated tool registry: [data.py](data.py)
- License terms: [LICENSE](LICENSE)
