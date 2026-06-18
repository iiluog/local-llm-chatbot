# ChatBot-AIO

An **all-in-one** conversational chatbot in Python, powered by a local LLM (Meta Llama 3.1 8B Instruct, quantized Q4_K_M) running through `llama-cpp-python`.

It combines **RAG** (Retrieval-Augmented Generation) with a ChromaDB vector store, persistent multi-chat management, optional audio I/O (speech-to-text and text-to-speech), and three usage modes: **CLI**, **REST API**, and **desktop GUI**.

> Interactions and system prompts are in Italian by default. The default persona is configured for the Twitch streamer "BigJammy", but it can be customized via the system prompt.

---

## Features

- 🧠 **Local LLM** — on-device inference with Llama 3.1 8B via `llama-cpp-python`, with token streaming support.
- 📚 **RAG** — document loading, chunking, embedding with `sentence-transformers`, and semantic search over ChromaDB.
- 💬 **Multiple chats** — separate conversation histories stored as JSON, with create/load/delete support.
- 🎚️ **Context management** — token counting and automatic history truncation to stay within the context window.
- 🔊 **Optional audio** — microphone recording (`pyaudio`), Whisper transcription, and TTS with `pyttsx3`.
- 🖥️ **Three interfaces** — command line, Flask REST server, and PyQt GUI.

---

## Project structure

```
chatbot-aio/
├── api.py                    # REST API server (Flask)
├── main.py                   # Chatbot class and CLI interface
├── gui_pyqt.py               # PyQt graphical interface
├── gpu_check.py              # GPU/CUDA availability check
├── requirements.txt
│
├── audio/                    # Audio I/O
│   ├── player.py             #   Text-to-Speech (pyttsx3)
│   ├── recorder.py           #   Audio recording (pyaudio)
│   └── transcriber.py        #   Speech-to-Text (Whisper)
│
├── chat/                     # Conversation management
│   ├── history.py            #   Single conversation + token management
│   ├── history_manager.py    #   Multi-chat management
│   └── llm_manager.py        #   Llama model interface
│
├── config/                   # Configuration
│   ├── config_Meta_Llama_3_1_8B_Instruct_Q4_K_M.py  # Model params and prompts
│   └── paths.py              #   Paths (generates _private.py if missing)
│
├── rag/
│   └── document_processor.py # ChromaDB vector store and document processing
│
├── data/                     # Sample data (persona, brand lists)
└── assets/                   # UI assets (microphone icon)
```

---

## Requirements

- Python 3.9+
- A Llama 3.1 8B Instruct model in GGUF format (Q4_K_M quantization recommended)
- (Optional) A CUDA-capable GPU to speed up inference
- (Optional, for audio) A Whisper model and TTS binaries

## Installation

```bash
git clone <repo-url>
cd chatbot-aio

# (recommended) virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

For audio features (not included in `requirements.txt`):

```bash
pip install pyaudio faster-whisper
```

> **Note:** `requirements.txt` lists `langchain_-community` due to a typo; the correct package name is `langchain-community`.

## Configuration

On first run, `config/paths.py` automatically generates a `config/_private.py` file with a template to fill in with your local paths:

```python
# config/_private.py
llm_model        = "/path/to/model/Meta-Llama-3.1-8B-Instruct-Q4_K_M.gguf"
audio_model      = "/path/to/model/whisper"      # only if using audio
audio_model_json = "..."
audio_output     = "..."
piper_exe        = "..."
```

Model parameters (context size, temperature, top-p/top-k, GPU layers, system prompt) live in `config/config_Meta_Llama_3_1_8B_Instruct_Q4_K_M.py`.

To verify that the GPU is available:

```bash
python gpu_check.py
```

---

## Usage

### CLI

```bash
python main.py
```

Commands available during a session:

| Command    | Description                          |
|------------|--------------------------------------|
| `/new`     | Create a new chat                    |
| `/load`    | Load an existing chat                |
| `/list`    | List saved chats                     |
| `/delete`  | Delete a chat                        |
| `/process` | Index a document for RAG             |
| `/reset`   | Reset the current conversation       |
| `exit`     | Quit                                 |

### REST API

```bash
python api.py
```

Starts a Flask server at `http://0.0.0.0:5050`.

| Method | Endpoint  | Description                       |
|--------|-----------|-----------------------------------|
| `POST` | `/chat`   | Send a message and get a response |
| `POST` | `/reset`  | Reset the conversation            |

Example:

```bash
curl -X POST http://localhost:5050/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello!"}'
```

### Desktop GUI

```bash
python gui_pyqt.py
```

A PyQt interface with a multi-chat selector, streaming responses, and optional audio recording (automatic transcription with Whisper).

---

## How it works

**Response generation:** user input → semantic search in RAG (ChromaDB) → context assembly → LLM inference → response with token management.

**RAG pipeline:** document uploaded → split into chunks (~500 tokens, 200 overlap) → embedding with `sentence-transformers` → stored in ChromaDB → queried by similarity.

**Token management:** maximum context window of 2048 tokens (300 reserved); the oldest history is truncated when the available space is exceeded.

Runtime data is saved in:
- `chat_histories/` — conversation histories (JSON)
- `chromadb/` — RAG vector store

---

## Audio feature status

The audio features are **partially implemented**: recording is disabled by default (`use_audio=False`) and the TTS player is still incomplete. The GUI supports recording → Whisper transcription → automatic send when audio is enabled.
