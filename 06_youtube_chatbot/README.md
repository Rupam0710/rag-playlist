# 06 · YouTube Chatbot (RAG with LangChain)

**Video:** _add link from the playlist_

**Source notebook:** [Colab — YouTube chatbot](https://colab.research.google.com/drive/1pat55z_iiLqzInsLi3sWS2wekFCXprQW?usp=sharing)

## What this module covers

First end-to-end RAG system: ask questions about a YouTube video using its transcript.

## Key concepts

- Transcript loading -> split -> embed -> store
- Retriever + prompt + LLM chain
- Putting all four RAG stages together

## What the notebook does

[`notebooks/youtube_chatbot.ipynb`](notebooks/youtube_chatbot.ipynb) builds a Q&A bot over one video's transcript (default video ID `Gfr50f6ZBvo`), one RAG stage at a time:

| Step | What happens |
|------|--------------|
| 1a · Ingestion | `YouTubeTranscriptApi().fetch(video_id, languages=["en"])`, joined into one string |
| 1b · Splitting | `RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)` |
| 1c/1d · Embed + store | `OpenAIEmbeddings("text-embedding-3-small")` into a `FAISS` vector store |
| 2 · Retrieval | `vector_store.as_retriever(search_type="similarity", search_kwargs={"k": 4})` |
| 3 · Augmentation | A `PromptTemplate` that answers only from the transcript context, else says "I don't know" |
| 4 · Generation | `ChatOpenAI("gpt-4o-mini", temperature=0.2)` |
| Chain | `RunnableParallel({context, question}) \| prompt \| llm \| StrOutputParser()` — the same flow as one `invoke` |

## Folder layout

```text
06_youtube_chatbot/
├── README.md
├── notebooks/
│   └── youtube_chatbot.ipynb   # Follow-along notebook
└── scripts/                    # Cleaned-up scripts (none yet)
```

## Running the notebook

Needs `OPENAI_API_KEY` in the repo-root `.env` (see `.env.example`) and internet access (YouTube transcript + OpenAI).

```bash
uv run jupyter lab 06_youtube_chatbot/notebooks/youtube_chatbot.ipynb
```

Videos without English captions raise `TranscriptsDisabled` / `NoTranscriptFound`; pick another `video_id`.

## Notes

- The notebook is copied from the Colab linked above, with these changes so it runs in this repo:
  - The API key is loaded from `.env` with `load_dotenv()`. **The original first cell hardcoded a real OpenAI key — it was not copied, and that key should be revoked** since it sits in the shared Colab.
  - Dropped the `!pip install` cell — dependencies come from `pyproject.toml`.
  - `YouTubeTranscriptApi.get_transcript(...)` no longer exists in `youtube-transcript-api` 1.x; it is now `YouTubeTranscriptApi().fetch(...)`, and snippets are objects (`chunk.text`), not dicts.
  - `RecursiveCharacterTextSplitter` is imported from `langchain_text_splitters` (the `langchain.text_splitter` path is gone in LangChain 1.x).
  - Saved cell outputs were cleared.
- Checked: all imports resolve and the transcript fetch works live for the default video. **Not run** end to end against OpenAI, so answers may differ from the video.
- The `vector_store.get_by_ids([...])` cell uses a chunk ID from the original run; it will return nothing for your run. Take one from `vector_store.index_to_docstore_id` instead.

_Add your own notes here._

## Checklist

- [ ] Watch the video
- [ ] Follow along in `notebooks/`
- [ ] Clean up a runnable version in `scripts/`
- [ ] Move reusable code into `src/rag_playlist/`
