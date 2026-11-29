### Day 13 - Complete RAG System

**Topic:** Chat with Documents

**Work Done:**

- Combined all components into one pipeline: Loader → Splitter → Embeddings → ChromaDB → Retriever → LLM.
- Wrote a prompt that instructs the model to answer only from the given context and say "I don't know" if the answer is not found.
- Built the RAG chain using LangChain with `RunnablePassthrough`, the retriever, the prompt and `StrOutputParser`.
- Created a chat-with-documents flow where the user asks questions and gets answers from the PDF.
- Added source citations by showing the file name and page number of the retrieved chunks.
- Added chat history so follow-up questions can be understood (history-aware retrieval).
- Tested the system with questions whose answers are present in the document and questions that are not.
- Compared answers with and without retrieved context to see the effect of RAG.
- Tuned chunk size, overlap and `k` to improve answer accuracy.

**Concepts Covered:**

- **RAG chain:** A pipeline that retrieves relevant context and passes it to the LLM to generate a grounded answer.
- **Grounding:** Forcing the model to base its answer on the provided documents.
- **Source citation:** Showing where the answer came from so it can be verified.
- **History-aware retrieval:** Rewriting follow-up questions using chat history so the retriever finds the right chunks.
- **Context stuffing:** Inserting all retrieved chunks into a single prompt.

**Learning:**

- Understood the end-to-end RAG workflow and how each component affects the final answer.
- Learned how to reduce hallucination using strict prompts and source citations.

---
