# LangChain-Crash_Course

## Notebook 04 — Basic RAG

Run `uv pip install -r requirements.txt` in the project virtual environment. Select that kernel in VS Code, restart it and run the cells in order. The notebook embeds text chunks locally and uses FAISS to retrieve relevant passages.

If importing `HuggingFaceEmbeddings` fails with a missing `ModelProfile`, check the integration version. This course pairs `langchain-core==0.2.43` with `langchain-huggingface==0.0.3`.
