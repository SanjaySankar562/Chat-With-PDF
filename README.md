# Chat with your PDF

Upload a PDF and ask questions about it. Answers come only from your document, and if the answer isn't in it, the app says "Not in your notes." Every answer shows the exact parts of the PDF it came from.

**Live demo:** https://chat-with-pdf-sanjay.streamlit.app/
(On the free Streamlit plan the app sleeps when nobody uses it. If it says "This app has gone to sleep", click the button to wake it; it takes about a minute.)


## How it works

This is a small retrieval-augmented generation (RAG) app. It follows five steps: Read, Cut, Store, Search, Ask.

1. **Read:** `pypdf` extracts the text from every page.
2. **Cut:** the text is split into overlapping chunks: 1000 characters with a 200-character overlap for normal PDFs, 100 characters with a 20-character overlap for very short ones. The overlap keeps a sentence that crosses a chunk boundary from being lost.
3. **Store:** each chunk goes into ChromaDB, which turns it into an embedding (a list of numbers that captures its meaning). Every PDF gets its own collection, so chunks from different PDFs never mix.
4. **Search:** your question is embedded the same way, and ChromaDB returns the 3 closest chunks by distance. No AI is used in this step.
5. **Ask:** only the 2 best chunks and your question are sent to the LLM, with a prompt that says to answer only from these notes. This keeps answers grounded in the document and cuts down on made-up answers.

The "Sources" panel under each answer shows the chunks found, their distance and a match percentage, and which ones were sent to the LLM.

## Tech stack

| Part | Tool |
| --- | --- |
| UI and hosting | Streamlit, Streamlit Community Cloud |
| PDF reading | pypdf |
| Vector store and embeddings | ChromaDB (default embedding function) |
| LLM | Groq API, model `openai/gpt-oss-20b` |
| Language | Python |

## Run it locally

```bash
git clone https://github.com/SanjaySankar562/Chat-With-PDF.git
cd Chat-With-PDF
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Get a free API key from https://console.groq.com, then create `.streamlit/secrets.toml`:

```toml
GROQ_API_KEY = "your-key-here"
```

Run the app:

```bash
streamlit run app.py
```

Never commit `secrets.toml`. Add `.streamlit/secrets.toml` to `.gitignore`.

## Deploying on Streamlit Cloud

1. Push the repo to GitHub.
2. Create a new app on https://share.streamlit.io and point it at `app.py`.
3. In the app's **Settings → Secrets**, add `GROQ_API_KEY = "your-key-here"`.

`requirements.txt` installs `pysqlite3-binary` on Linux only, because Streamlit Cloud's built-in SQLite is too old for ChromaDB. The top of `app.py` swaps it in; on Windows and Mac those lines do nothing.

## Handled cases

- **Scanned PDFs with no text:** the app shows a warning and disables the question box.
- **API failures:** if Groq can't be reached or the key is missing, the app shows a clear error instead of crashing.
- **Repeat uploads:** processing is cached per PDF (by a hash of the file), so asking more questions doesn't re-read or re-embed it.
- **New uploads:** a new PDF starts a fresh chat.
- **Displayed text:** answers and chunks are HTML-escaped before display.

## Limitations and next steps

- Chunks are split by character count, not by sentence or paragraph, so a chunk can start mid-word.
- The vector store is in memory, so it resets when the app restarts.
- Only the top 2 chunks are used, so questions that need information spread across the whole document may get partial answers.
- Possible next steps: sentence-aware chunking, a persistent vector store, page numbers in citations, and a small evaluation set of questions with expected answers.

## Acknowledgement

Built while learning RAG from Error Makes Clever.
