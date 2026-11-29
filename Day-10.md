### Day 10 - Embeddings

**Topic:** Text Embeddings and Semantic Search

**Work Done:**

- Learned what embeddings are and how text is converted into numerical vectors.
- Generated embeddings using OpenAI embedding models (`text-embedding-3-small`) through `OpenAIEmbeddings`.
- Generated free embeddings using Hugging Face models (`sentence-transformers/all-MiniLM-L6-v2`) through `HuggingFaceEmbeddings`.
- Used `embed_query()` for a single query and `embed_documents()` for multiple chunks.
- Checked the embedding dimensions (e.g., 384, 1536) for different models.
- Calculated cosine similarity between sentences using NumPy to find how close they are in meaning.
- Tested that similar sentences have high similarity scores while unrelated sentences have low scores.
- Compared the results of different embedding models on the same set of sentences.

**Concepts Covered:**

- **Embedding:** A numerical vector representation of text that captures its meaning.
- **Semantic search:** Searching by meaning instead of exact keywords.
- **Cosine similarity:** A measure of how similar two vectors are, based on the angle between them.
- **Embedding dimension:** The length of the vector; different models produce different sizes.
- **Embedding model vs LLM:** Embedding models convert text to vectors, while LLMs generate text.

**Learning:**

- Understood how embeddings make it possible to find relevant text based on meaning.
- Learned how to choose between paid (OpenAI) and free (Hugging Face) embedding models.

---
