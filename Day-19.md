### Day19 - LCEL & Agent Pipelines (MediAssist Use Case)

**Topic:** LangChain Expression Language applied to MediAssist workflows

**Work Done:**

- Learned LCEL and used the pipe operator (`|`) to connect Prompt | Model | Output Parser.
- Built a chain that answers policyholder questions about MediAssist health insurance policies (coverage, waiting period, exclusions).
- Used `RunnablePassthrough` to pass the customer query along with the retrieved policy context.
- Used `RunnableLambda` to add custom steps such as cleaning the claim query and formatting the policy details.
- Used `RunnableParallel` to run policy lookup and claim status lookup at the same time.
- Used `RunnableBranch` to route queries to different chains: cashless claim, reimbursement claim, policy information or grievance.
- Rebuilt the policy-document RAG chain from Week 2 using LCEL.
- Built an agent pipeline: Customer Query → Router → Policy RAG / Claim Status Tool → LLM → Output Parser.
- Added `with_fallbacks()` and `with_retry()` so the pipeline keeps working if the model or tool fails.
- Ran chains using `invoke()`, `batch()` and `stream()` to process single and multiple customer queries.
- Ensured sample data contained no real policyholder information, in line with MediAssist's data confidentiality policy.

**Concepts Covered:**

- **LCEL:** A declarative way to build chains by connecting components with the `|` operator.
- **Runnable:** The standard interface for every LCEL component (`invoke`, `batch`, `stream`).
- **RunnableBranch:** Routing queries to the right chain, such as cashless vs reimbursement.
- **RunnableParallel:** Running several lookups on the same input at once.
- **Fallbacks and retries:** Backup steps that keep the pipeline reliable.

**Learning:**

- Learned to build clean, modular pipelines for insurance and claims-related queries.
- Understood how LCEL helps automate TPA tasks like policy Q&A and claim query routing.

---
