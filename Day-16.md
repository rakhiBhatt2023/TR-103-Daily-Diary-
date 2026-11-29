## 📅 Week 3: AI Agents & Automation

### Day 16 - Introduction to AI Agents

**Topic:** Agents vs Tools and Agent Workflow

**Work Done:**

- Learned what AI agents are and how they differ from simple chatbots and RAG pipelines.
- Studied the difference between tools and agents: a tool performs one action, an agent decides which tool to use and when.
- Understood the agent workflow: LLM → Tool → Result → LLM → Final Answer.
- Learned the reasoning loop of an agent: Thought → Action → Observation → Answer (ReAct pattern).
- Studied the main components of an agent: LLM (brain), tools, memory and prompt/instructions.
- Explored examples of agent use cases such as web search, calculators, database queries and email automation.
- Learned how function calling (tool calling) works in OpenAI models.
- Made a simple function-calling request where the model returned the tool name and arguments in JSON.
- Executed the function in Python and sent the result back to the model to get the final answer.

**Concepts Covered:**

- **AI agent:** A system where an LLM decides what actions to take and which tools to use to complete a task.
- **Tool:** A function the LLM can call, such as search, calculator or an API.
- **Agent vs chain:** A chain follows fixed steps, while an agent decides its steps dynamically.
- **ReAct pattern:** Reasoning and acting in a loop until the task is complete.
- **Function calling:** A model feature that returns structured tool calls instead of plain text.
- **Observation:** The result returned by a tool that the LLM uses for its next step.

**Learning:**

- Understood how agents decide and act using tools to solve multi-step tasks.
- Learned how function calling forms the foundation of AI agents.

---
