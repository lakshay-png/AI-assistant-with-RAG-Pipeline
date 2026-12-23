# 🤖 AI Assistant with RAG Pipeline

A command-line AI assistant that answers company-policy questions from a **private knowledge base** using a custom **Retrieval-Augmented Generation (RAG)** pipeline. It cites the source of every answer, calls tools (knowledge-base search, weather and MCP tools) in a **chained tool-calling loop**, streams responses token by token and remembers conversations across sessions.

> The sample knowledge base is for a fictional company, **Zorvex Technologies**, and covers leave, medical, HR, hiring, tech, incident-report and travel-expense policies. Swap in your own `.txt` files to use it for any domain.

---

## ✨ Features

- **Custom RAG pipeline (no RAG framework):** chunking, embedding, cosine-similarity retrieval and source-grounded answers, all written from scratch with NumPy and the OpenAI SDK.
- **Source citations:** answers end with the file and chunk they came from, for example `(leave_policy.txt #3)`.
- **Hallucination control:** the system prompt forces the model to answer company questions *only* from retrieved text, and to say *"I could not find this in the knowledge base."* when the answer is missing.
- **Agentic tool-calling loop:** the model can chain up to `MAX_STEPS = 5` tool calls to resolve one question.
- **MCP client:** connects to a local MCP (Model Context Protocol) server over stdio and exposes its tools to the model alongside the local tools.
- **Persistent vector store:** embeddings are saved to `vector_store.json`, so the knowledge base is embedded only once instead of on every launch.
- **Streaming responses:** output is printed token by token for a fast first response.
- **Persistent chat memory:** every chat is saved as JSON; resume the last chat on startup or switch chats with commands.
- **Works with any OpenAI-compatible API:** OpenAI, Ollama, or any other provider that supports the same API, configured through `.env`.

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Language | Python 3.10+ |
| LLM / Embeddings | OpenAI Python SDK (works with OpenAI, Ollama or any OpenAI-compatible endpoint) |
| Vector math | NumPy (cosine similarity) |
| Vector store | Local JSON file |
| Tool protocol | MCP via `fastmcp` (stdio transport) |
| HTTP | `requests` (weather via [wttr.in](https://wttr.in)) |
| Config | `python-dotenv` |

---

## 🏗️ Architecture

```
                         ┌─────────────────────────┐
   User question ──────► │  simple_ai_assistant.py │  chat loop, streaming, commands
                         └───────────┬─────────────┘
                                     │  messages + tool definitions
                                     ▼
                         ┌─────────────────────────┐
                         │   LLM (OpenAI-compat.)  │
                         └───────────┬─────────────┘
                       tool call?    │
              ┌──────────────────────┴───────────────────────┐
              ▼                                              ▼
   ┌─────────────────────┐                        ┌─────────────────────┐
   │  Local tools        │                        │  MCP client         │
   │  tools.py           │                        │  mcp_client.py      │
   │  • search_knowledge │                        │  (stdio) ──► MCP    │
   │    _base            │                        │  server tools       │
   │  • get_city_weather │                        └─────────────────────┘
   └─────────┬───────────┘
             ▼
   ┌─────────────────────┐        ┌────────────────────────────┐
   │  rag.py             │◄──────►│ knowledge_base/*.txt       │
   │  embed + cosine     │        │ knowledge_base/vector_     │
   │  similarity search  │        │ store.json (cached vectors)│
   └─────────────────────┘        └────────────────────────────┘

   memory.py ──► saves / loads each conversation as a JSON file
```

### How the RAG pipeline works

1. **Load:** every `.txt` file in the knowledge base folder is read.
2. **Chunk:** each file is split into sections on blank lines (one section = one chunk) and tagged with its source file and chunk ID.
3. **Embed:** each chunk is converted to a vector by the embedding model.
4. **Store:** chunks and vectors are saved to `vector_store.json` and reused on later launches.
5. **Retrieve:** the user's question is embedded and compared with every chunk by **cosine similarity**. The top matches are returned (top 2 by default in `search_knowledge_base`).
6. **Generate:** the retrieved text goes back to the LLM, which answers only from it and cites the source.

### How the tool-calling loop works

For each user question the assistant runs up to 5 rounds. In each round the model either answers or requests one or more tools. The router in `simple_ai_assistant.py` sends each request to either a local tool or the MCP server, appends the result to the conversation, and asks the model again. If the model never produces a final answer within the step limit, the assistant replies with a safe fallback message.

---

## 📁 Project Structure

```
AI-assistant-with-RAG-Pipeline/
├── simple_ai_assistant.py    # Main entry point: chat loop, streaming, tool router, commands
├── rag.py                    # RAG engine: load, chunk, embed, store and search
├── tools.py                  # Local tools + tool schemas (knowledge-base search, weather)
├── mcp_client.py             # MCP client: connects to the MCP server and exposes its tools
├── memory.py                 # Saves, loads and lists chat sessions as JSON
├── Utilities/
│   └── utilities.py          # Debug logger (enabled with DEBUG=True)
├── mcp_servers/
│   ├── utilityServer.py      # MCP server launched by the client
│   └── weatherServer.py      # Weather MCP server
├── knowledge_base/
│   ├── *.txt                 # Source documents (leave, medical, HR, hiring, tech, RCA, travel)
│   └── vector_store.json     # Cached embeddings (auto-generated)
└── .gitignore
```

---

## ⚙️ Setup and Installation

### Prerequisites

- Python **3.10 or newer**
- An API key for an OpenAI-compatible provider, **or** [Ollama](https://ollama.com) running locally
- Git

### 1. Clone the repository

```bash
git clone https://github.com/lakshay-png/AI-assistant-with-RAG-Pipeline.git
cd AI-assistant-with-RAG-Pipeline
```

### 2. Create and activate a virtual environment

```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install openai python-dotenv numpy requests fastmcp
```

### 4. Create your `.env` file

Create a file named `.env` in the project root:

```env
# --- API (any OpenAI-compatible endpoint) ---
BASE_URL=https://api.openai.com/v1
API_KEY=your_api_key_here

# --- Models ---
MODEL=gpt-4o-mini
EMBED_MODEL=text-embedding-3-small

# --- Paths ---
KB_FOLDER=knowledge_base
VECTOR_STORE_FILE=knowledge_base/vector_store.json
CHAT_FOLDER=chats

# --- Debug logs for tool calls (True / False) ---
DEBUG=True
```

**Using Ollama instead (free, runs locally):**

```env
BASE_URL=http://localhost:11434/v1
API_KEY=ollama
MODEL=llama3.1
EMBED_MODEL=nomic-embed-text
```

```bash
ollama pull llama3.1
ollama pull nomic-embed-text
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

> ⚠️ The saved `vector_store.json` was built with one specific embedding model. If you change `EMBED_MODEL`, delete `knowledge_base/vector_store.json` so it is rebuilt, because vectors from different models cannot be compared.

---

## ▶️ Running the Application

Run from the **project root folder** (the MCP client locates its server using a relative path):

```bash
python simple_ai_assistant.py
```

On the first run, the assistant embeds the knowledge base and creates `vector_store.json`. On later runs it loads the saved vectors instantly.

### Chat commands

| Command | What it does |
|---|---|
| `/new` | Start a fresh chat (the old one stays saved) |
| `/chats` | List all saved chats |
| `/resume` | Pick a saved chat to continue |
| `exit`, `quit`, `bye`, `goodbye` | Close the assistant |
| `Ctrl + C` while streaming | Stop the current response |

### Example questions

```
How many days of casual leave do I get?
What is the process for claiming travel expenses?
What's the weather in Jaipur?
```

Answers about company policy end with a citation, for example `(leave_policy.txt #0)`.

---

## 🖼️ Screenshots

> Add a screenshot or short demo GIF of the assistant answering a policy question here.

```
![Demo](docs/demo.png)
```

---

## 🧪 Adding Your Own Knowledge

1. Add `.txt` files to `knowledge_base/`. Separate sections with a **blank line**, because each section becomes one chunk.
2. Delete `knowledge_base/vector_store.json`.
3. Run the assistant again. It re-embeds everything automatically.

---

## ⚠️ Known Limitations

- **Setup files missing:** there is no `requirements.txt` or `.env.example` yet, so dependencies and settings are listed in this README instead.
- **MCP server files:** the MCP client expects tools from `mcp_servers/utilityServer.py`, but the server files in this repository are currently empty. The assistant needs a working MCP server there to start, and the system prompt expects it to provide the time and user-city tools.
- **Brute-force search:** retrieval compares the query against every chunk. That is fine for small knowledge bases but would need a vector database (FAISS, Chroma and similar) at larger scale.
- **Chunking by blank line:** it works well for short, structured policy documents but not for long unstructured text.
- **Command-line only:** there is no web interface yet.
- **No automated tests yet.**

---

## 🚀 Future Improvements

- Add `requirements.txt`, `.env.example` and a working MCP server
- Swap the JSON store for FAISS or Chroma
- Smarter chunking with overlap and a token limit
- Web UI (Streamlit or React)
- Unit tests for retrieval and tool routing
- Docker support

---

## 👤 Author

**Lakshay Karwa**
[GitHub](https://github.com/lakshay-png)