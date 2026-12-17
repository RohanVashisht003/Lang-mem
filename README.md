# Lang-mem

# Lang-mem — Short-Term Memory in LangGraph

A minimal, practical implementation of **short-term (thread-scoped) memory** using **LangGraph** and **LangChain**. It demonstrates how to persist conversation state across turns and trim older messages safely to stay within context window limits.

---

## Features

- **Thread-scoped conversation memory** via LangGraph checkpointers (retains context within a `thread_id`).
- **State management** using `MessagesState` and the `add_messages` reducer.
- **Message trimming / deletion** using `RemoveMessage` to remove older messages while keeping recent context intact.
- **Safe ID checks** to avoid validation errors when removing messages without an `id`.

---

## Prerequisites

- Python 3.10+
- An LLM provider API key (e.g., `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, etc.)

---

## Installation

```bash
git clone <your-repo-url>
cd Lang-mem

python -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

pip install -U langchain langchain-core langgraph
