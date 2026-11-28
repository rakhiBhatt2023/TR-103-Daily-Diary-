### Day 6 - Building a Basic Chatbot

**Topic:** Chatbot, Conversation Handling and Streamlit

**Work Done:**

- Built a basic command-line chatbot in Python using the OpenAI chat completions API.
- Stored the conversation as a list of messages with `system`, `user` and `assistant` roles.
- Implemented conversation history so the model remembers earlier messages in the chat.
- Added a system prompt to define the chatbot's personality and rules.
- Limited the history length to manage token usage and avoid context overflow.
- Learned the basics of Streamlit: `st.title`, `st.text_input`, `st.chat_input`, `st.chat_message` and `st.button`.
- Used `st.session_state` to keep the chat history between reruns.
- Built a simple chat UI in Streamlit and ran it with `streamlit run app.py`.
- Added streaming responses so the answer appears word by word.

**Concepts Covered:**

- **Conversation handling:** Sending previous messages with each request so the model has context.
- **Context window:** The maximum number of tokens a model can read in one request.
- **Session state:** Streamlit's way of storing data across page reruns.
- **Streaming:** Showing the response as it is generated for a better user experience.
- **Streamlit:** A Python library for building web apps for data and AI projects without frontend code.

**Learning:**

- Understood that LLMs are stateless and memory has to be managed by the application.
- Learned how a chat backend and a Streamlit UI work together.

---
