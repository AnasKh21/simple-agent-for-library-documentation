# Simple Agent for Library Documentation

A conversational AI agent built with **LangGraph** that connects to multiple **MCP (Model Context Protocol)** servers to answer questions about code library documentation and museum collections.

This project was built as part of an **IBM Skills Network lab**. The lab provides pre-configured API keys and a specific model name (`gpt-5-nano`). If you want to run it outside the lab environment, you will need your own API keys and will need to replace the model name with a real OpenAI model (e.g. `gpt-4o-mini`).

---

## How It Works

```
User input
    │
    ▼
MultiServerMCPClient
    ├── Context7 (HTTP)   →  code library documentation tools
    └── Met Museum (STDIO) →  museum collection search tools
    │
    ▼
ReAct Agent  (Reasoning + Acting loop)
    ├── Decides which tool to call based on the user's question
    ├── Calls the tool, gets results
    └── Formulates a natural language response
    │
    ▼
InMemorySaver  →  full conversation history kept across turns
    │
    ▼
CLI loop  →  user can keep asking questions until they quit
```

### Two MCP transports

| Server | Transport | Why |
|---|---|---|
| Context7 | `streamable_http` | Remote server accessible over HTTPS |
| Met Museum | `stdio` | Local process launched via `npx`, communicates over stdin/stdout |

---

## Installation

**Prerequisites:** Python 3.10+, Node.js (for the Met Museum MCP server via `npx`)

```bash
# 1. Clone the repository
git clone https://github.com/your-username/simple-agent-for-library-documentation.git
cd simple-agent-for-library-documentation

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate      # macOS / Linux
# .venv\Scripts\activate       # Windows

# 3. Install Python dependencies
pip install -r requirements.txt
```

---

## Configuration

```bash
# Copy the example file and add your real keys
cp .env.example .env
```

Edit `.env`:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

If you want to use IBM Watsonx instead (uncomment the relevant lines in `main.py`):

```env
WATSONX_APIKEY=your_watsonx_api_key_here
WATSONX_URL=https://us-south.ml.cloud.ibm.com
WATSONX_PROJECT_ID=your_project_id_here
```

> **Note:** Also update `model="gpt-5-nano"` in `main.py` to a real model such as `"gpt-4o-mini"` when running outside the IBM Skills Network lab.

---

## Usage

```bash
python main.py
```

The agent will introduce itself, then enter a menu loop:

```
Menu:
1. Ask the agent a question
2. Quit
Enter your choice (1 or 2):
```

**Example questions:**
- *"How do I use the requests library in Python?"*
- *"Show me artworks from ancient Egypt in the Met Museum."*
- *"What parameters does the LangGraph StateGraph accept?"*

The agent remembers the full conversation history within a session, so follow-up questions work naturally.

---

## Project Structure

```
.
├── main.py           # Agent setup and CLI loop
├── requirements.txt  # Python dependencies
├── .env.example      # Environment variable template
├── .gitignore        # Files excluded from git
└── README.md
```

---

## Dependencies

| Package | Purpose |
|---|---|
| `langchain-mcp-adapters` | Connects LangChain agents to MCP servers |
| `langgraph` | Agent framework (ReAct loop + memory) |
| `langchain-openai` | OpenAI model integration |
| `langchain-ibm` | IBM Watsonx model integration |
