### Day 20 - RAG on Meeting Transcript

**Topic:** Embeddings & ChromaDB Integration for the AI Meeting Assistant

**Work Done:**

- Took the transcripts and summaries from Days 22-24 as input for the RAG module of the AI Meeting Assistant.
- Used sample MediAssist meetings (claims team review, policy discussion, grievance handling) with no real policyholder data.
- Split the transcripts using `RecursiveCharacterTextSplitter` with a suitable chunk size and overlap.
- Kept timestamps and meeting names in the chunk metadata so answers can point to the exact part of the meeting.
- Created embeddings for the chunks using OpenAI / Hugging Face embedding models.
- Stored the chunks in ChromaDB with `persist_directory`, using a separate collection for each meeting.
- Built a retriever with `as_retriever()` and tuned `k` for better answers.
- Created a RAG chain using LCEL: Question → Retriever → Prompt → LLM → Answer.
- Wrote a prompt that tells the model to answer only from the transcript and say "Not mentioned in the meeting" if the answer is missing.
- Added chat history so follow-up questions such as "Who is responsible for that?" work correctly.
- Tested questions like "What decisions were taken?", "What are the pending action items?" and "What was discussed about claim TAT?".
- Showed the source chunks and timestamps along with each answer.

**Concepts Covered:**

- **RAG on transcripts:** Answering questions from meeting content instead of the model's general knowledge.
- **Metadata (timestamps):** Extra details stored with each chunk to trace the answer back to the source.
- **Collection per document:** Keeping each meeting's embeddings separate so answers do not get mixed.
- **Grounded answers:** Restricting the model to the transcript to avoid hallucination.
- **History-aware retrieval:** Using chat history to understand follow-up questions.

**Learning:**

- Learned how to apply RAG to real transcript data and ask questions about a meeting.
- Understood how embeddings, ChromaDB and LCEL work together in the final project.

---
