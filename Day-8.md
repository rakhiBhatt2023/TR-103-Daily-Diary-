## 📅 Week 2: Retrieval-Augmented Generation (RAG)

### Day 8 - Introduction to RAG & Document Loaders

**Topic:** RAG Basics and Loading Documents

**Work Done:**

- Learned the limitations of LLMs: outdated knowledge, hallucination and no access to private data.
- Studied what RAG is and why it is used to solve these problems.
- Understood the RAG architecture: Load → Split → Embed → Store → Retrieve → Generate.
- Compared RAG with fine-tuning and with plain prompting.
- Installed LangChain and the required libraries (`langchain`, `langchain-community`, `pypdf`).
- Loaded PDF files using `PyPDFLoader` and text files using `TextLoader`.
- Explored other loaders such as `WebBaseLoader`, `CSVLoader` and `DirectoryLoader`.
- Inspected the loaded `Document` objects, including `page_content` and `metadata` (source, page number).

**Concepts Covered:**

- **RAG (Retrieval-Augmented Generation):** Fetching relevant information from external data and giving it to the LLM along with the question.
- **Hallucination:** When a model generates confident but incorrect or made-up answers.
- **Document loader:** A component that reads data from files, websites or databases into a standard format.
- **Document object:** LangChain's structure holding the text (`page_content`) and its `metadata`.
- **Knowledge cutoff:** The date after which the model has no training data.

**Learning:**

- Understood how RAG reduces hallucination by grounding answers in real documents.
- Learned how to load data from different sources into a LangChain pipeline.

---
