### Day 4 - Running Local LLMs

**Topic:** Local Language Models

**Work Done:**

- Installed Ollama and downloaded a small open-source model (e.g., Llama 3 / Mistral / Phi) using `ollama pull`.
- Ran the model from the terminal using `ollama run` and tested basic prompts.
- Connected to the local model from Python using the `ollama` library and through its local REST API (`localhost:11434`).
- Loaded a model with Hugging Face `transformers` and ran inference on the local machine.
- Compared response speed, quality and resource usage (RAM/CPU/GPU) between the local model and the OpenAI API.
- Learned about model sizes (1B, 7B, 13B) and how they affect hardware requirements.

**Concepts Covered:**

- **Local LLM:** A model that runs on your own machine without sending data to an external server.
- **Quantization:** Reducing model precision (e.g., 4-bit) to make it smaller and faster with a small loss in quality.
- **Parameters (7B, 13B):** The size of the model; more parameters usually means better output but higher hardware needs.
- **Ollama:** A tool that makes it easy to download and run open-source LLMs locally.
- **Local vs Cloud:** Local gives privacy and no API cost; cloud gives better quality and no hardware setup.

**Learning:**

- Understood the trade-offs of local vs cloud LLMs in terms of cost, privacy, speed and quality.
- Learned how to run and call an LLM without an internet connection.

---
