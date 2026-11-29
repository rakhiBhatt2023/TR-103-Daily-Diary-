### Day 11 - Vector Databases & ChromaDB

**Topic:** Vector Stores and Similarity Search

**Work Done:**

- Learned why normal databases are not suitable for semantic search and why vector databases are needed.
- Studied popular vector databases such as ChromaDB, FAISS, Pinecone and Weaviate.
- Installed ChromaDB and the `langchain-chroma` integration.
- Created a Chroma vector store from document chunks using `Chroma.from_documents()`.
- Stored embeddings with their metadata and unique IDs.
- Used `persist_directory` to save the database on disk and reloaded it later without re-embedding.
- Ran similarity search using `similarity_search()` and `similarity_search_with_score()`.
- Added, updated and deleted documents in an existing collection.
- Filtered search results using metadata (e.g., by source or page number).

**Concepts Covered:**

- **Vector database:** A database built to store embeddings and quickly find the most similar vectors.
- **ChromaDB:** An open-source, lightweight vector database commonly used in RAG projects.
- **Collection:** A group of embeddings, documents and metadata stored together in Chroma.
- **Persistence:** Saving the vector store on disk so embeddings are created only once.
- **Similarity search (top-k):** Retrieving the k chunks most similar to the query.
- **Metadata filtering:** Narrowing down search results using stored attributes.

**Learning:**

- Understood how vector stores enable fast and meaningful retrieval over large amounts of text.
- Learned how to store, search and manage embeddings using ChromaDB.

---
