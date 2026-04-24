# 🏦 Retail Banking Advisory Bot

An AI-powered chatbot that answers customer queries about retail banking products by reading your bank's own PDF documents - giving accurate, source-cited responses using **Retrieval-Augmented Generation (RAG)**.

> Built with Python · Streamlit · LangChain · HuggingFace Embeddings · ChromaDB · Google Gemini API

---

## 📌 Table of Contents

- [What It Does](#-what-it-does)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the App](#-running-the-app)
- [Usage Guide](#-usage-guide)
- [Architecture Deep Dive](#-architecture-deep-dive)
- [Key Design Decisions](#-key-design-decisions)
- [Troubleshooting](#-troubleshooting)

---

## ✨ What It Does

The Retail Banking Advisory Bot is a two-phase AI system:

1. **Offline (once):** Reads all your bank's PDF documents, splits them into chunks, converts them into vector embeddings, and stores them in a local ChromaDB vector database.
2. **Runtime (every query):** When a user asks a question, the bot retrieves the most relevant document chunks and passes them — along with the question — to Google Gemini to generate a grounded, accurate answer.

**Key features:**
- 📄 **Document-Grounded** — Answers only from verified bank PDFs. Never hallucinates beyond the knowledge base.
- 🔍 **Source-Cited** — Every answer shows the source PDF filename and page number.
- 💬 **Multi-Session Chat** — Persistent conversation history with rename, delete, and sidebar navigation.
- 🔒 **Privacy-First** — Embeddings run locally on your machine via HuggingFace. Bank data never leaves your server.
- 💡 **Suggested Queries** — Sidebar quick-access buttons for common banking questions.

---

## 🔁 How It Works

```
PHASE 1 — Offline (run once)
────────────────────────────────────────────────────────────────
PDF Files  →  PyPDF Loader  →  Text Chunker  →  Embeddings  →  ChromaDB
(data/)       (LangChain)      (800 chars,      (all-MiniLM    (./chroma_db)
                                100 overlap)     -L6-v2)

PHASE 2 — Runtime (every user query)
────────────────────────────────────────────────────────────────
User Query  →  Embed Query  →  ChromaDB Search  →  Top 3 Chunks
            →  Build Prompt (System + Context + Question)
            →  Gemini Flash (LLM)
            →  Answer + Source Citations  →  Streamlit UI
```

---

## 📁 Project Structure

```
retail-banking-advisory-bot/
│
├── data/                   # ← Put your bank PDF files here
│   └── (your_bank_docs.pdf)
│
├── chroma_db/              # Auto-created by ingest.py — do not edit manually
│   └── (vector embeddings stored here)
│
├── ingest.py               # Phase 1: Reads PDFs and builds the vector database
├── app.py                  # Phase 2: Streamlit chatbot application
├── requirements.txt        # Python dependencies
├── .env                    # Your API keys (create this — see Configuration)
└── .gitignore
```

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **UI** | Streamlit | Chat interface, sidebar, session management |
| **LLM** | Google Gemini Flash (`gemini-flash-latest`) | Generates answers from retrieved context |
| **Orchestration** | LangChain (`RetrievalQA`, `PromptTemplate`) | Chains retrieval + LLM into a single pipeline |
| **Embeddings** | HuggingFace `all-MiniLM-L6-v2` | Converts text to 384-dim vectors — runs **locally** |
| **Vector DB** | ChromaDB | Stores and searches vector embeddings on disk |
| **PDF Loading** | LangChain `PyPDFLoader` + `DirectoryLoader` | Loads all PDFs from the `data/` folder |
| **Text Splitting** | `RecursiveCharacterTextSplitter` | Splits docs into 800-char chunks with 100-char overlap |
| **Config** | `python-dotenv` | Loads API keys from `.env` file |

---

## ✅ Prerequisites

- Python 3.9 or higher
- A free **Google AI Studio API key** ([get one here](https://aistudio.google.com/app/apikey))
- At least one bank PDF document to use as the knowledge base
- ~500MB disk space for the HuggingFace embedding model (auto-downloaded on first run)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/GautamJagthap/retail-banking-advisory-bot.git
cd retail-banking-advisory-bot
```

### 2. Create and Activate a Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate — macOS / Linux
source venv/bin/activate

# Activate — Windows
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

> **Note:** The first install may take a few minutes. `sentence-transformers` downloads the `all-MiniLM-L6-v2` model (~90MB) the first time it runs.

---

## ⚙️ Configuration

### 1. Create your `.env` file

In the project root, create a file named `.env`:

```bash
touch .env   # macOS / Linux
# or just create the file manually on Windows
```

Add your Google Gemini API key:

```env
GOOGLE_API_KEY=your_google_api_key_here
```

> Get a free API key at [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey). The free tier allows 15–20 requests per minute.

### 2. Add Your Bank PDF Documents

Place all your bank policy/product PDF files inside the `data/` folder:

```
data/
├── Home_Loan_Policy.pdf
├── Savings_Account_Guide.pdf
├── Credit_Card_Terms.pdf
└── FD_Interest_Rates.pdf
```

> The bot will answer questions **only** based on these documents. Add as many PDFs as needed.

---

## ▶️ Running the App

### Step 1 — Build the Knowledge Base (run once)

```bash
python ingest.py
```

You should see output like:

```
--- 📂 Step 1: Loading PDFs from 'data' folder ---
Successfully loaded 84 pages from your documents.
--- ✂️ Step 2: Chunking Documents (NLP Logic) ---
Created 312 text chunks for the database.
--- 🧠 Step 3: Generating Embeddings (Deep Learning) ---
--- 💾 Step 4: Saving to ChromaDB ---

✅ Success! Your Retail Banking Knowledge Base is ready.
A folder named 'chroma_db' has been created in your project directory.
```

> Re-run `ingest.py` any time you add or update PDFs in the `data/` folder.

### Step 2 — Launch the Chatbot

```bash
streamlit run app.py
```

The app will open automatically in your browser at `http://localhost:8501`.

---

## 💬 Usage Guide

Once the app is running:

1. **Ask a question** in the chat input at the bottom, e.g.:
   - *"What are the current home loan interest rates?"*
   - *"Compare savings and current accounts"*
   - *"What documents are needed for a personal loan?"*

2. **Use Suggested Queries** — Click the sidebar buttons for quick common questions.

3. **View Sources** — Expand the "📚 Verified Sources" section under each answer to see exactly which PDF and page the answer came from.

4. **Manage Conversations** — Use the sidebar to:
   - Start a new chat (`➕ Start New Chat`)
   - Switch between past conversations
   - Rename a chat (click `⚙️` → type new name → Save)
   - Delete a chat (click `⚙️` → Delete)

---

## 🏗 Architecture Deep Dive

### Phase 1 — `ingest.py` (Offline Pipeline)

```python
# 1. Load all PDFs from the data/ folder
loader = DirectoryLoader('./data', glob="./*.pdf", loader_cls=PyPDFLoader)
documents = loader.load()
# Each page → Document object with metadata: {source, page}

# 2. Split into chunks
text_splitter = RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=100)
chunks = text_splitter.split_documents(documents)
# 100-char overlap ensures context isn't lost at chunk boundaries

# 3. Generate embeddings locally
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
# 384-dimensional vectors, runs on CPU, no API call

# 4. Persist to ChromaDB
vector_db = Chroma.from_documents(chunks, embeddings, persist_directory="./chroma_db")
```

### Phase 2 — `app.py` (Runtime Pipeline)

```python
# Load the persisted DB (cached — loads once per Streamlit session)
@st.cache_resource
def load_db():
    embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
    return Chroma(persist_directory="./chroma_db", embedding_function=embeddings)

# Initialise Gemini LLM
llm = ChatGoogleGenerativeAI(model="gemini-flash-latest", google_api_key=api_key, max_retries=3)

# Custom prompt — instructs the bot to stay within the document context
prompt_template = """You are a Senior Retail Banking Advisor. Use the following context to answer.
If the answer isn't in the context, politely say you don't know and suggest contacting a branch.

Context: {context}
Question: {question}
Answer:"""

# Build the RAG chain: retriever fetches top 3 matching chunks
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    chain_type="stuff",          # All chunks stuffed into one prompt
    retriever=vector_db.as_retriever(search_kwargs={"k": 3}),
    return_source_documents=True # Enables source citation
)
```

### Session State Management

The app uses `st.session_state` for multi-session chat management:

```python
st.session_state.all_chats      # Dict of all conversations: {id: {title, messages}}
st.session_state.active_chat_id # Currently displayed conversation
st.session_state.clicked_question  # Tracks sidebar suggestion button clicks
```

Each chat ID is a Unix timestamp (`str(int(time.time()))`), ensuring uniqueness. Every state mutation calls `st.rerun()` to reflect changes immediately.

---

## 🎯 Key Design Decisions

**Why RAG instead of fine-tuning?**
Bank documents change frequently (interest rates, policy updates). RAG lets you update the knowledge base by simply re-running `ingest.py` — no model retraining required.

**Why local embeddings (HuggingFace)?**
The `all-MiniLM-L6-v2` model runs entirely on your machine. Bank customer data never gets sent to an external embedding API, which is important for compliance and data privacy.

**Why ChromaDB?**
It stores everything in a local folder (`./chroma_db`) with no separate database server needed. It integrates natively with LangChain and supports cosine similarity search out of the box.

**Why `chunk_size=800` with `chunk_overlap=100`?**
800 characters is large enough to contain a complete policy clause or rate table while staying well within LLM context limits. The 100-character overlap prevents information from being silently cut off at boundaries.

**Why `k=3` retrieved chunks?**
Returning the top 3 most relevant chunks gives the LLM enough context to answer most banking queries while keeping the prompt concise and token-efficient.

---

## 🛠 Troubleshooting

**`❌ Error: 'data' folder is missing or empty`**
Add at least one PDF to the `data/` folder before running `ingest.py`.

**`🚨 Quota Limit Reached (429 error)`**
You've hit the Gemini free tier rate limit (15–20 requests/minute). Wait 60 seconds and try again, or upgrade your Google AI Studio plan.

**`⚠️ Technical Error: ...`**
Check that your `.env` file exists in the project root and that `GOOGLE_API_KEY` is set correctly with no extra spaces or quotes.

**ChromaDB returns no results / poor answers**
Re-run `ingest.py` after adding new PDFs. The `chroma_db/` folder must be regenerated to include new documents.

**Slow first load**
The HuggingFace model (`all-MiniLM-L6-v2`) is downloaded on first use (~90MB). Subsequent runs use the cached model and load much faster.

---

## 📄 License

This project is open source. Feel free to fork, modify, and use it for your own banking or document Q&A projects.

---

*Built with ❤️ using Python, LangChain, and Google Gemini.*
