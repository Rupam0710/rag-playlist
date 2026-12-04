# 04 · Vector Stores

**Video:** _add link from the playlist_

**Source notebook:** [Colab — Chroma vector store demo](https://colab.research.google.com/drive/1VwOywJ9LPSIpKWKj9vueVoexSCzGHXNC?usp=sharing)

## What this module covers

Embedding documents and storing them in a vector database for fast similarity search, using Chroma as the example.

## Key concepts

- Embedding models turn text into vectors; `OpenAIEmbeddings` is used here
- A vector store keeps vectors + documents + metadata and answers similarity queries
- Chroma persists to disk (`persist_directory`) and groups data into named collections
- Add, search (with and without scores), metadata filtering, update and delete

## What the notebook does

[`notebooks/chroma_vector_store.ipynb`](notebooks/chroma_vector_store.ipynb) builds a small Chroma collection from five `Document`s — IPL players, each with a `team` in the metadata — and walks through the CRUD operations:

| Step | Call | What it shows |
|------|------|---------------|
| Create | `Chroma(embedding_function=…, persist_directory=…, collection_name='sample')` | A persisted collection |
| Add | `add_documents(docs)` | Embeds and stores the docs; returns their ids |
| View | `get(include=['embeddings','documents','metadatas'])` | Everything stored |
| Search | `similarity_search(query, k=2)` | The 2 closest documents to "Who among these are a bowler?" |
| Score | `similarity_search_with_score(query, k=2)` | Same, with distances (lower = closer) |
| Filter | `similarity_search_with_score(query="", filter={"team": …})` | Metadata filtering — only Chennai Super Kings players |
| Update | `update_document(document_id, document)` | Replace one document's content |
| Delete | `delete(ids=[…])` | Remove a document |

## Folder layout

```text
04_vector_stores/
├── README.md
├── notebooks/
│   └── chroma_vector_store.ipynb   # Follow-along notebook
└── scripts/                        # Cleaned-up scripts (none yet)
```

## Running the notebook

Needs `OPENAI_API_KEY` in the repo-root `.env` (see `.env.example`), because the documents are embedded with OpenAI.

```bash
uv run jupyter lab 04_vector_stores/notebooks/chroma_vector_store.ipynb
```

Run the cells top to bottom. The Chroma data is written to [`data/vectorstore/ipl_chroma`](../data/vectorstore), which is git-ignored. Delete that folder to start from an empty collection; otherwise re-running the add cell stores the documents a second time.

## Notes

- The notebook is copied from the Colab linked above, with these changes so it runs in this repo:
  - API key is loaded from `.env` with `load_dotenv()` instead of being set in the first cell.
  - Dropped the `!pip install` cell — dependencies come from `pyproject.toml`.
  - Imports use `langchain_community.vectorstores` and `langchain_core.documents`; the old `langchain.vectorstores` and `langchain.schema` paths no longer exist in current LangChain.
  - Chroma persists to `data/vectorstore/` instead of a folder next to the notebook.
  - The update and delete cells use the ids returned by `add_documents` instead of a hardcoded UUID from the original run.
  - Saved cell outputs were cleared, because they held the original run's ids and embedding vectors.
- Every cell was run against Chroma with fake embeddings to check the add / search / filter / update / delete flow. It has **not** been run with real OpenAI embeddings, so the search results shown in the video may rank slightly differently.
- `langchain_community`'s `Chroma` prints a deprecation notice; the maintained alternative is the standalone `langchain-chroma` package.

_Add your own notes here._

## Checklist

- [ ] Watch the video
- [ ] Follow along in `notebooks/`
- [ ] Clean up a runnable version in `scripts/`
- [ ] Move reusable code into `src/rag_playlist/`
