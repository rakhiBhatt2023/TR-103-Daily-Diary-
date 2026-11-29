### Day 18 - Debugging & Mini Project: AI Agent

**Topic:** Advanced Agent Workflows and Week 3 Mini Project

**Work Done:**

- Learned common agent problems: wrong tool selection, bad arguments, infinite loops, hallucinated tool outputs and parsing errors.
- Debugged agents using `verbose=True`, `set_debug(True)` and custom callback handlers to trace each step.
- Explored LangSmith tracing to view prompts, tool calls, latency and token usage.
- Fixed issues by improving tool descriptions, adding input validation and tightening the system prompt.
- Added `max_iterations`, timeouts and error messages returned from tools to make the agent stable.
- Built an advanced workflow with multiple tools: weather, news, calculator, web search and a RAG document tool.
- Added a router step so the agent picks between a RAG tool and an API tool based on the query.
- Added memory and human approval for sensitive actions in the final agent.
- Built the Streamlit UI showing the chat, the tools used and the intermediate steps in an `st.expander`.
- Tested the agent with single-tool, multi-tool and no-tool queries, and fixed bugs.
- Revised all Week 3 topics: agents, custom tools, API integration, HITL, LangChain agents and LCEL.
- Pushed the project to GitHub with a `requirements.txt`, `.gitignore` and README.

**Concepts Covered:**

- **Agent debugging:** Tracing each thought, tool call and result to find where the agent goes wrong.
- **Tracing (LangSmith):** Recording every step of a run to analyze performance and errors.
- **Callbacks:** Hooks that let you log or monitor events during a chain or agent run.
- **Routing:** Directing a query to the most suitable tool or chain.
- **Agent reliability:** Using limits, validation, fallbacks and approvals to keep agents safe and stable.

**Learning:**

- Learned how to debug and improve agent behavior using traces and better tool design.
- Completed an AI agent with tool calling and understood how all Week 3 concepts work together.

---
