# 03 · Text Splitters

**Video:** _add link from the playlist_

**Source code & data:** [campusx-official/langchain-text-splitters](https://github.com/campusx-official/langchain-text-splitters)

## What this module covers

Splitting documents into chunks that fit the context window while keeping meaning intact.

## Key concepts

- Chunk size and chunk overlap
- Length-based, structure-based and semantic splitting
- `RecursiveCharacterTextSplitter` — tries paragraph → line → word → character separators in turn
- `RecursiveCharacterTextSplitter.from_language(...)` — language-aware separators for Markdown and code

## Splitters covered

| Strategy | Script | Splitter | Input | Needs |
|----------|--------|----------|-------|-------|
| Length-based | [`length_based.py`](scripts/length_based.py) | `CharacterTextSplitter` (`separator=''`, 200 chars) | [`data/dl-curriculum.pdf`](data/dl-curriculum.pdf) — 23 pages become 98 chunks | — |
| Text-structure-based | [`text_structure_based.py`](scripts/text_structure_based.py) | `RecursiveCharacterTextSplitter` (500 chars) | Inline text on space exploration — fits in 1 chunk | — |
| Document-structure-based (Markdown) | [`markdown_splitting.py`](scripts/markdown_splitting.py) | `RecursiveCharacterTextSplitter.from_language(Language.MARKDOWN)` (200 chars) | Inline README-style text — 3 chunks | — |
| Document-structure-based (code) | [`python_code_splitting.py`](scripts/python_code_splitting.py) | `RecursiveCharacterTextSplitter.from_language(Language.PYTHON)` (300 chars) | Inline Python class — 2 chunks | — |
| Semantic-meaning-based | [`semantic_meaning_based.py`](scripts/semantic_meaning_based.py) | `SemanticChunker` (embedding breakpoints, std-dev threshold 3) | Inline text mixing two topics | `OPENAI_API_KEY` |

## Folder layout

```text
03_text_splitters/
├── README.md
├── notebooks/                      # Follow-along notebooks (none yet)
├── scripts/                        # One runnable script per splitting strategy
│   ├── length_based.py
│   ├── text_structure_based.py
│   ├── markdown_splitting.py
│   ├── python_code_splitting.py
│   └── semantic_meaning_based.py
└── data/                           # Sample input used by length_based.py
    └── dl-curriculum.pdf
```

## Running the scripts

From the repo root. `length_based.py` finds `data/` relative to its own file, so the working directory doesn't matter.

```bash
uv run python 03_text_splitters/scripts/length_based.py
uv run python 03_text_splitters/scripts/text_structure_based.py
uv run python 03_text_splitters/scripts/markdown_splitting.py
uv run python 03_text_splitters/scripts/python_code_splitting.py

# Calls OpenAI embeddings — set OPENAI_API_KEY in .env first
uv run python 03_text_splitters/scripts/semantic_meaning_based.py
```

## Notes

- The scripts are copied from the CampusX repo linked above, with two changes:
  - Imports come from `langchain_text_splitters` instead of `langchain.text_splitter`, which no longer exists in current LangChain.
  - `length_based.py` resolves the PDF from the script's location (`DATA_DIR`) rather than the working directory.
- `SemanticChunker` lives in `langchain-experimental`, which this PR adds to `pyproject.toml`.
- The first four scripts have been run and work. `semantic_meaning_based.py` imports fine but has **not** been run end to end, since it needs an OpenAI key.
- `dl-curriculum.pdf` is the same file used in [`02_document_loaders`](../02_document_loaders/data).

_Add your own notes here._

## Checklist

- [ ] Watch the video
- [ ] Follow along in `notebooks/`
- [ ] Clean up a runnable version in `scripts/`
- [ ] Move reusable code into `src/rag_playlist/`
