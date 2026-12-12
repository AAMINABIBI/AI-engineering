## 04. LangGraph Agent Chatbot

`04_LangGraph_Agent_Chatbot.ipynb` builds a chatbot step by step with LangGraph, from a single LLM node to a tool-using agent with memory.

**Covered**

- State, nodes and edges with `StateGraph`
- Groq-hosted `openai/gpt-oss-20b` as the LLM
- Tool calling: Tavily web search and custom math functions
- Agent loop with `ToolNode` and `tools_condition`
- Sending email through a Gmail tool
- Conversation memory with `MemorySaver` and thread IDs
- Portfolio assistant using a system prompt
- Streaming with `updates` and `values` modes

**Setup (Google Colab secrets)**

| Secret name | Used for |
|---|---|
| `FROQ_AF` | Groq API key |
| `TAVILY_API_KEY` | Tavily search |
| `Gmail_Key` | Gmail app password |

**Note:** the email tool sends without asking for confirmation. This is a learning demo, so add a confirmation step before using it in a public app.
