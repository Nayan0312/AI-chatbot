# LangGraph AI Chatbot with Tools

A production-style AI chatbot built using **LangGraph**, **LangChain**, and the **Groq API** that demonstrates agentic AI workflows with dynamic tool calling, embedding-based retrieval, and multi-step reasoning. The chatbot intelligently selects external tools based on user queries, retrieves relevant information, and generates grounded responses using a graph-based execution flow.

---

## Features

- 🧠 LangGraph-powered agentic workflow
- ⚡ Groq LLM integration for fast inference
- 🔍 Dynamic tool selection and execution
- 📚 Wikipedia Search integration
- 📄 Arxiv Search integration
- 🌐 DuckDuckGo Search integration
- 🔎 Embedding-based semantic retrieval
- 🔄 Multi-step reasoning with conditional graph routing
- 💬 Stateful conversational workflow
- 🛠️ Modular and extensible architecture

---

## Architecture

```text
                    User Query
                         │
                         ▼
                  LangGraph Agent
                         │
                  LLM Decision Node
                         │
        ┌──────────┬──────────┬──────────┬──────────┐
        ▼          ▼          ▼          ▼
   Wikipedia     Arxiv   DuckDuckGo  Embedding Search
        │          │          │          │
        └──────────┴──────────┴──────────┘
                     │
                     ▼
             Context Aggregation
                     │
                     ▼
                 Groq LLM
                     │
                     ▼
                Final Response
```

---

## Tech Stack

- Python
- LangGraph
- LangChain
- Groq API
- HuggingFace Embeddings
- FAISS
- Wikipedia Tool
- Arxiv Tool
- DuckDuckGo Search
- Jupyter Notebook

---

## Project Structure

```text
Langgraph_Chatbot_With_Tools.ipynb
│
├── Environment Setup
├── Groq LLM Initialization
├── Embedding Model
├── Tool Definitions
│   ├── Wikipedia
│   ├── Arxiv
│   └── DuckDuckGo
├── LangGraph State Definition
├── Agent Nodes
├── Conditional Routing
├── Graph Compilation
└── Interactive Chat Interface
```

---

## Workflow

1. The user submits a query.
2. The LangGraph agent analyzes the request.
3. The Groq LLM determines whether external tools are required.
4. Relevant tools (Wikipedia, Arxiv, DuckDuckGo, or embedding-based retrieval) are executed.
5. Retrieved information is combined into a unified context.
6. The Groq LLM generates the final grounded response.
7. The response is returned to the user.

---

## Key Concepts Demonstrated

- LangGraph agent orchestration
- Multi-step reasoning
- Tool calling
- Dynamic workflow routing
- Retrieval-Augmented Generation (RAG)
- Embedding-based semantic retrieval
- Prompt engineering
- Stateful conversational AI
- Modular agent architecture

---

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/LangGraph-AI-Chatbot.git
cd LangGraph-AI-Chatbot
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

Launch the notebook:

```bash
jupyter notebook Langgraph_Chatbot_With_Tools.ipynb
```

---

## Future Improvements

- Integrate MCP-compatible tools
- Add long-term conversational memory
- Support additional vector databases such as ChromaDB and Qdrant
- Deploy as a FastAPI application
- Add OpenTelemetry or LangSmith tracing
- Implement evaluation pipelines with RAGAS or DeepEval

---

## Learning Outcomes

This project demonstrates practical experience with:

- Agentic AI workflows
- LangGraph orchestration
- Groq LLM integration
- Tool calling
- Retrieval-Augmented Generation (RAG)
- Embedding-based retrieval
- Prompt engineering
- Production-style chatbot architecture

---

## License

This project is licensed under the MIT License.
