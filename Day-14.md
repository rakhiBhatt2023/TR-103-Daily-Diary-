### Day 14 - Mini Project: PDF/Document Q&A Chatbot

**Topic:** Streamlit Integration and Week 2 Revision

**Work Done:**

- Planned the features: PDF upload, document processing, chat interface, source display and a clear/reset option.
- Built the Streamlit UI with `st.file_uploader` to upload one or more PDF files.
- Saved the uploaded files temporarily and loaded them using `PyPDFLoader`.
- Split the documents with `RecursiveCharacterTextSplitter` and created embeddings for the chunks.
- Stored the chunks in ChromaDB and built the retriever from it.
- Connected the RAG chain to the chat UI using `st.chat_input`, `st.chat_message` and `st.session_state`.
- Displayed the answer along with the source file name and page number in an `st.expander`.
- Used `st.spinner` to show progress while the document is being processed.
- Used `st.cache_resource` to avoid re-creating the vector store on every rerun.
- Added error handling for empty files, unreadable PDFs and API failures.
- Tested the chatbot with different PDFs and questions, and fixed bugs.
- Revised all Week 2 topics: RAG, loaders, splitters, embeddings, ChromaDB, retrievers and LangChain.
- Pushed the project to GitHub with a `requirements.txt`, `.gitignore` and README.

**Concepts Covered:**

- **File upload handling:** Reading user-uploaded files and processing them inside the app.
- **Caching:** Storing expensive results (like the vector store) so the app runs faster.
- **Session state:** Keeping the chat history and vector store available across reruns.
- **End-to-end RAG application:** Combining the ingestion pipeline, retrieval and UI into one product.

**Learning:**

- Completed a working Document Question Answering chatbot.
- Understood how all Week 2 concepts connect in a real RAG application.

---
