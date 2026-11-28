### Day 3 - OpenAI & Hugging Face Integration

**Topic:** Connecting to LLM Providers

**Work Done:**

- Created an OpenAI account, generated an API key and stored it in the `.env` file.
- Installed the `openai` library and made the first API call using the chat completions endpoint.
- Experimented with parameters like `temperature`, `max_tokens` and `top_p` to see how they change the output.
- Created a Hugging Face account and generated an access token.
- Explored the Hugging Face Hub and tested models using the `transformers` library and the Inference API.
- Sent the same prompt to OpenAI and Hugging Face models and compared the responses.
- Handled basic errors such as invalid API key, rate limits and timeouts using `try/except`.

**Concepts Covered:**

- **LLM API:** A way to use a hosted model by sending a prompt over HTTP and receiving a response.
- **Chat roles:** `system`, `user` and `assistant` messages that structure a conversation.
- **Temperature:** Controls randomness; low gives focused answers, high gives creative answers.
- **Tokens:** Chunks of text the model reads and generates; usage and cost depend on them.
- **Hugging Face Hub:** A platform hosting thousands of open-source models and datasets.

**Learning:**

- Understood how to call hosted LLMs through APIs and how model parameters affect responses.
- Learned the difference between closed-source (OpenAI) and open-source (Hugging Face) models.

---
