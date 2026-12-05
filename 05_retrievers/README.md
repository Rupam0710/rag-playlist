# 05 · Retrievers

**Video:** _add link from the playlist_

**Source notebook:** [Colab — Retrievers demo](https://colab.research.google.com/drive/1vuuIYmJeiRgFHsH-ibH_NUFjtdc5D9P6?usp=sharing)

## What this module covers

Different strategies for fetching the most relevant chunks for a query: a retriever takes a query string and returns a list of `Document`s.

## Key concepts

- A retriever is any object with `.invoke(query)` → `list[Document]`; a vector store is just one way to build one
- `vectorstore.as_retriever()` wraps similarity search; `search_kwargs={"k": …}` sets how many chunks come back
- **MMR** (maximal marginal relevance) trades relevance against diversity, controlled by `lambda_mult`
- **Multi-query** has an LLM rewrite the question several ways, retrieves for each and merges the results
- **Contextual compression** has an LLM trim each retrieved document down to the part that answers the query

## What the notebook does

[`notebooks/retrievers.ipynb`](notebooks/retrievers.ipynb) walks through five retrievers:

| Retriever | Call | What it shows |
|-----------|------|---------------|
| Wikipedia | `WikipediaRetriever(top_k_results=2, lang="en")` | A retriever backed by a live data source — no vector store or embeddings |
| Vector store | `Chroma.from_documents(…).as_retriever(search_kwargs={"k": 2})` | Same results as `similarity_search`, behind the retriever interface |
| MMR | `FAISS…as_retriever(search_type="mmr", search_kwargs={"k": 3, "lambda_mult": 0.5})` | Diverse results instead of near-duplicates |
| Multi-query | `MultiQueryRetriever.from_llm(retriever=…, llm=ChatOpenAI(…))` | Runs a vague query ("How to improve energy levels…") through several LLM rewrites; printed side by side with plain similarity results |
| Contextual compression | `ContextualCompressionRetriever(base_retriever=…, base_compressor=LLMChainExtractor.from_llm(llm))` | Only the photosynthesis sentences survive from documents that mix topics |

## Folder layout

```text
05_retrievers/
├── README.md
├── notebooks/
│   └── retrievers.ipynb   # Follow-along notebook
└── scripts/               # Cleaned-up scripts (none yet)
```

## Running the notebook

Needs `OPENAI_API_KEY` in the repo-root `.env` (see `.env.example`): documents are embedded with OpenAI, and the multi-query and compression retrievers call `gpt-3.5-turbo`. The Wikipedia cell needs internet access.

```bash
uv run jupyter lab 05_retrievers/notebooks/retrievers.ipynb
```

Run the cells top to bottom — later cells reuse names such as `docs` and `vectorstore` and overwrite them.

## Notes

- The notebook is copied from the Colab linked above, with these changes so it runs in this repo:
  - The API key is loaded from `.env` with `load_dotenv()`. **The original first cell hardcoded a real OpenAI key — it was not copied, and that key should be revoked** since it sits in the shared Colab.
  - Dropped the `!pip install` cell — dependencies come from `pyproject.toml` (`wikipedia` and `langchain-classic` were added for this module).
  - `MultiQueryRetriever`, `ContextualCompressionRetriever` and `LLMChainExtractor` are imported from `langchain_classic.retrievers…`; the old `langchain.retrievers…` path no longer exists in LangChain 1.x.
  - Saved cell outputs were cleared.
- Every cell was run with fake embeddings and a fake LLM to check the imports and wiring, and the Wikipedia retriever was checked live. It has **not** been run against real OpenAI models, so rankings and compressed text in the video may differ.
- `langchain_community` prints a deprecation notice for `Chroma`, `FAISS` and `WikipediaRetriever`; standalone integration packages (e.g. `langchain-chroma`) are the maintained alternative.

_Add your own notes here._

## Checklist

- [ ] Watch the video
- [ ] Follow along in `notebooks/`
- [ ] Clean up a runnable version in `scripts/`
- [ ] Move reusable code into `src/rag_playlist/`
