### Day 5 - Prompt Engineering

**Topic:** Prompts, Templates and Structured Outputs

**Work Done:**

- Practiced writing clear prompts with a role, task, context and output format.
- Tried prompting techniques: zero-shot, few-shot, chain-of-thought and role-based prompting.
- Compared outputs of vague prompts vs well-structured prompts on the same task.
- Created reusable prompt templates with variables using LangChain `PromptTemplate` and `ChatPromptTemplate`.
- Used system prompts to control the tone, style and behavior of the model.
- Generated structured outputs in JSON format and parsed them in Python using `json` and Pydantic models.
- Used LangChain output parsers (`JsonOutputParser`, `PydanticOutputParser`) to validate the response.
- Handled invalid or incomplete JSON responses with basic error handling.

**Concepts Covered:**

- **Prompt engineering:** Designing inputs so the model gives accurate and useful responses.
- **Zero-shot / Few-shot:** Asking without examples vs giving a few examples to guide the model.
- **Chain-of-thought:** Asking the model to reason step by step for better answers on complex tasks.
- **Prompt template:** A reusable prompt with placeholders that are filled at runtime.
- **System prompt:** Instructions that set the model's role and rules for the whole conversation.
- **Structured output:** Getting responses in a fixed format (JSON) so they can be used directly in code.

**Learning:**

- Learned how prompt quality directly affects the quality of the response.
- Understood how structured outputs make LLM responses reliable for applications.

---
