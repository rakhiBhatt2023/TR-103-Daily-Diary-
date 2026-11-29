### Day 12 - Retrievers & LangChain Basics

**Topic:** Retrieval Pipeline

**Work Done:**

- Learned the core building blocks of LangChain: models, prompts, chains, retrievers and output parsers.
- Converted the Chroma vector store into a retriever using `as_retriever()`.
- Set the number of results to fetch using `search_kwargs={"k": 4}`.
- Tried different search types: `similarity`, `mmr` (Maximal Marginal Relevance) and `similarity_score_threshold`.
- Used `retriever.invoke(query)` to fetch relevant chunks for a user question.
- Built a prompt template that takes the retrieved context and the question together.
- Created a simple retrieval pipeline: Question → Retriever → Prompt → LLM → Answer.
- Printed the retrieved chunks with their metadata to check source and page number.
- Tested the pipeline with different queries and checked whether the retrieved context was relevant.

**Concepts Covered:**

- **Retriever:** A component that takes a query and returns the most relevant documents.
- **Top-k:** The number of chunks returned for each query.
- **MMR (Maximal Marginal Relevance):** A search method that balances relevance and diversity to avoid repeated results.
- **Score threshold:** Returning only the results that cross a minimum similarity score.
- **Chain:** A sequence of steps where the output of one step becomes the input of the next.
- **Context injection:** Passing the retrieved text into the prompt so the LLM answers from it.

**Learning:**

- Understood how retrievers fetch relevant context for the LLM.
- Learned how the choice of search type and k value affects answer quality.

---
