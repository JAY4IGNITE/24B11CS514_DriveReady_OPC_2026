# Agentic AI Workshop

Repository for daily tasks, progressive agent architectures, and hands-on implementations in Agentic AI.

---

## Daily Task Tracker

### [DAY 1] Fundamentals & First API Call
- **Directory:** [`DAY1/`](file:///c:/Users/ramuv/AgenticAI/DAY1)
- **Detailed Guide:** [`DAY1/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY1/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY1/task.ipynb)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - Understanding LLM core mechanics: Next-token prediction, token estimation, temperature, context window limits, and statelessness.
  - Making the first API call to Groq using LangChain `ChatGroq` (`openai/gpt-oss-120b`).
  - Integrating safety checks using Meta Llama Prompt Guard (`meta-llama/llama-prompt-guard-2-22m`).
  - Interactive notebook testing interface with preset prompts.

---

### [DAY 2] Prompts, Memory, and Building an Agent
- **Directory:** [`DAY2/`](file:///c:/Users/ramuv/AgenticAI/DAY2)
- **Detailed Guide:** [`DAY2/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY2/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY2/task.ipynb)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **4-Pillar System Prompt:** Calibrating **Role**, **Facts** (catalogue prices, free delivery over ₹500, bulk discounts), **Rules** (unlisted item fallback: *"I'll check with the store manager..."*), and **Format** (concise, under 60 words).
  - **Few-Shot In-Context Prompting:** High-accuracy customer intent classifier returning exact labels (`order`, `inquiry`, `complaint`).
  - **Structured JSON Output:** Extracting unstructured conversational customer messages into database-ready order JSON schemas.
  - **Python Foundations for Agents:** Inventory dictionaries, type hints, docstrings, and `@log_call` execution logging decorators.
  - **Memory by Hand:** Stateful multi-turn conversation loop with sliding-window history trimming (`MAX_TURNS`) to preserve context window limits.
  - **Error Resilience:** Wrapping API calls in `try / except` to catch `RateLimitError` (429) or connection drops gracefully.
  - **Interactive Colab Dashboard:** `ipywidgets` interface featuring live chat bubbles, quick policy test presets, intent classifier tester, and JSON order extraction.
  - **Student's 10% Verification Suite:** Experiments testing temperature variations ($T=0.2$ vs $T=1.2$), hallucination boundaries, and memory window limits.

---

### [DAY 3] Prompt Templates, Memory, Evaluation & Agent Sneak Peek (Gemini API)
- **Directory:** [`DAY3/`](file:///c:/Users/ramuv/AgenticAI/DAY3)
- **Detailed Guide:** [`DAY3/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY3/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY3/task.ipynb)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **Gemini API Integration:** Migrated from Groq to `ChatGoogleGenerativeAI` (`gemini-3.5-flash-lite`) via `langchain-google-genai`.
  - **LCEL Chains & Memory:** `ChatPromptTemplate`, `MessagesPlaceholder("history")`, and `StrOutputParser()`.
  - **Automated Prompt Evaluation:** CSV-driven test harness (`tests.csv`, `brightpage_tests.csv`) measuring pass rates across prompt iterations.
  - **Temperature & Stability:** Comparing `temperature=0.3` vs two runs at `temperature=1.0`.
  - **LangChain Agent Sneak Peek:** `from langchain.agents import create_agent` and classifying BrightPage jobs as `plain code`, `one LLM call`, or `agent`.

---

### [DAY 4] Tools, Structured Records, Sheets & Agent Traces
- **Directory:** [`DAY4/`](file:///c:/Users/ramuv/AgenticAI/DAY4)
- **Detailed Guide:** [`DAY4/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY4/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY4/task.ipynb)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **Tool-Calling Agent:** `@tool` decorators (`get_stationery_price`, `is_store_open`, `check_delivery_fee`, `log_stationery_order`) wired into `create_agent` with `ChatGroq` (`openai/gpt-oss-20b`).
  - **Pydantic Validation & `with_structured_output`:** Enforced `StationeryOrder` schema and tested structured extraction on 5 messy BrightPage customer messages.
  - **Sheet Integration:** Connected to Google Sheets (`BrightPage Stationery Orders`) via `gspread` in Colab with a local CSV-backed `LocalWorksheet` mirror (`brightpage_orders.csv`).
  - **Customer Edge-Case Testing:** Verified `"scientific calculator"` (not in catalogue), missing delivery date, and `0 geometry box sets` prevent invalid sheet writes and added them to [`DAY3/brightpage_tests.csv`](file:///c:/Users/ramuv/AgenticAI/DAY3/brightpage_tests.csv) (13/13 passing).
  - **Trace Inspection & Break-It Test:** Counted model vs tool calls using `pretty_print()`, and verified how renaming `get_stationery_price` to `tool1` (`"does stuff"`) breaks tool selection before restoring it.

---

### [DAY 5] Memory (`InMemorySaver` + `thread_id`) & RAG (`ChromaDB`)
- **Directory:** [`DAY5/`](file:///c:/Users/ramuv/AgenticAI/DAY5)
- **Detailed Guide:** [`DAY5/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY5/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY5/task.ipynb)
- **Domain:** BrightPage Stationery & Office Supplies (+ 3-paragraph PDF Story RAG Lab)
- **Concepts & Implementation:**
  - **Thread Memory (`InMemorySaver` + `thread_id`):** Isolated multi-customer conversations (`"ravi"` vs `"sravani"`) combining recall, RAG policy answers, and sheet order logging.
  - **RAG with `ChromaDB` & `all-MiniLM-L6-v2`:** Indexed 16 BrightPage store policies/FAQs and exposed `@tool search_brightpage_faq` alongside Day 4 tools.
  - **Single-Agent Sign-Off (`tests.csv`):** Evaluated 18 test cases (13 BrightPage core/edge + 5 RAG policy tests) with a fresh `thread_id` per row, achieving **17/18 (94%)**.
  - **Multi-Paragraph PDF RAG Lab (`story_rag.pdf`):** Extracted and chunked *The Whispering Umbrella* (3 paragraphs) with `pypdf`, indexed in ChromaDB, and verified grounded Q&A plus honest refusal on unanswerable questions.

---

### [DAY 6] Workflows, Planning & LangGraph
- **Directory:** [`DAY6/`](file:///c:/Users/ramuv/AgenticAI/DAY6)
- **Detailed Guide:** [`DAY6/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY6/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY6/task.ipynb)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **Plain-Python Router to LangGraph `StateGraph`:** Implemented `Intent` structured classifier (`handle`), `BrightPageState` (`TypedDict`), `classify`, `ask_agent`, `answer_faq`, `take_order`, `other`, `route`, `add_conditional_edges`, and Mermaid PNG rendering (`brightpage_router_graph.png`).
  - **Focused Agents Inside Workflow Nodes:** Separated `faq_agent` (read-only pricing/FAQ/hours tools, no order logging) from `order_agent` (pricing + `log_stationery_order`) and a zero-LLM `other` branch.
  - **Streamed Routing & Customer Edge Cases:** Verified **8/8** messages via `graph.stream(..., stream_mode="updates")`, handling ambiguous inquiries, Telugu-English code-mixed requests, and greetings cleanly.
  - **Extended 4-Branch Workflow (`my_graph`):** Built `CustomShopState` with `complaint` routing and a post-order `review_order` node (`brightpage_extended_graph.png`) flagging bulk orders (`qty >= 10` or `discount > 0` or `total > 1000`) as `owner_review_required`.

---

### [DAY 7] VS Code, Hand-offs & Owner Approval
- **Directory:** [`DAY7/`](file:///c:/Users/ramuv/AgenticAI/DAY7)
- **Detailed Guide:** [`DAY7/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY7/README.md)
- **Entry Points:** [`app.py`](file:///c:/Users/ramuv/AgenticAI/DAY7/app.py), [`graph.py`](file:///c:/Users/ramuv/AgenticAI/DAY7/graph.py), [`tools.py`](file:///c:/Users/ramuv/AgenticAI/DAY7/tools.py), [`test_graph.py`](file:///c:/Users/ramuv/AgenticAI/DAY7/test_graph.py)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **Colab to VS Code Project:** Migrated from notebooks to modular `.py` files running inside the project `.venv` with `.env` and `.gitignore`.
  - **Typed State Hand-off:** `sales` extracts a Pydantic `StationeryOrder`, computes bulk discounts/delivery fees (`calculate_order_totals`), and passes `state["order"]` to `operations`.
  - **Human-in-the-Loop (`interrupt` & `Command(resume=...)`):** Pauses at `owner_approval` under `InMemorySaver()` (`thread_id`), routing `yes` → `operations` (`data/orders.csv`) and `no` → `decline`.
  - **Verification:** `test_graph.py` passes **4/4** (YES path, NO path, invalid item blocked at `sales`, and break-on-purpose double-save analysis).

---

### [DAY 8] An AI Workforce with a Supervisor
- **Directory:** [`DAY8/`](file:///c:/Users/ramuv/AgenticAI/DAY8)
- **Detailed Guide:** [`DAY8/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY8/README.md)
- **Entry Points:** [`app.py`](file:///c:/Users/ramuv/AgenticAI/DAY8/app.py), [`team.py`](file:///c:/Users/ramuv/AgenticAI/DAY8/team.py), [`agents.py`](file:///c:/Users/ramuv/AgenticAI/DAY8/agents.py), [`tools.py`](file:///c:/Users/ramuv/AgenticAI/DAY8/tools.py), [`test_team.py`](file:///c:/Users/ramuv/AgenticAI/DAY8/test_team.py)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **3-Role Team + Supervisor:** `marketing` (draft posts), `sales` (`create_agent` with `get_price`, `is_open`, `search_faq` on persistent `ChromaDB`), and `operations` (saves order + generates invoice), coordinated by `supervisor`.
  - **Shared-State Contract (`TeamState`):** Enforced one writer per key (`order` by `sales`, `approved` by `owner_approval`, `invoice` by `operations`, `post` by `marketing`, `next` by `supervisor`).
  - **Hybrid Routing & Loop Safety:** Deterministic code rules handle certain completion states first before falling back to `Decision` structured output; `recursion_limit=15` + `GraphRecursionError` guard prevents runaway loops.
  - **Auditing & Verification:** Persistent logging to `team.log` and **5/5** passing sign-off tests in `test_team.py`.

---

### [DAY 9] Capstone: Telegram, Google Sheets & Gmail
- **Directory:** [`DAY9/`](file:///c:/Users/ramuv/AgenticAI/DAY9)
- **Detailed Guide:** [`DAY9/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY9/README.md)
- **Entry Points:** [`bot.py`](file:///c:/Users/ramuv/AgenticAI/DAY9/bot.py), [`team.py`](file:///c:/Users/ramuv/AgenticAI/DAY9/team.py), [`agents.py`](file:///c:/Users/ramuv/AgenticAI/DAY9/agents.py), [`tools.py`](file:///c:/Users/ramuv/AgenticAI/DAY9/tools.py), [`test_day9.py`](file:///c:/Users/ramuv/AgenticAI/DAY9/test_day9.py)
- **Domain:** BrightPage Stationery & Office Supplies
- **Concepts & Implementation:**
  - **Adapter Architecture:** Kept `team.py` unchanged while plugging in Telegram (`bot.py`), Google Sheets (`gspread`), and Gmail (`smtplib.SMTP_SSL`) adapters.
  - **Async Telegram Front Door:** `python-telegram-bot` v22.8 with `/start`, `/myid`, `/menu`, `asyncio.to_thread(run_team, ...)` non-blocking execution, `OWNER_CHAT_ID` verification + `"Owner:"` spoofing guard, and inline `Approve` / `Decline` buttons (`CallbackQueryHandler`).
  - **Resilient Storage & Email:** `save_order()` writes to Google Sheets via service account (`credentials.json` + `SHEET_ID`) with automatic fallback to `data/orders.csv`, and `operations()` emails the invoice copy to `OWNER_EMAIL`.
  - **Verification:** `test_day9.py` passes **6/6** scenarios cleanly.

---

## Setup & Virtual Environment

- **Python Virtual Environment (`.venv`):**
  ```powershell
  cd C:\Users\ramuv\AgenticAI
  .venv\Scripts\Activate.ps1
  # Or install dependencies into a new venv:
  python -m venv .venv
  .venv\Scripts\pip install -r requirements.txt
  ```
- **API Keys & Secrets (`.env`):**
  - **Day 1, Day 2, Day 4–9** use **Groq API Key** (`GROQ_API_KEY`).
  - **Day 3** uses **Google Gemini API Key** (`GOOGLE_API_KEY` from [Google AI Studio](https://aistudio.google.com/app/apikey)).
  - **Day 9** additionally uses `TELEGRAM_BOT_TOKEN`, `OWNER_CHAT_ID`, `SHEET_ID`, `GMAIL_ADDRESS`, `GMAIL_APP_PASSWORD`, `OWNER_EMAIL` (see [`DAY9/.env.example`](file:///c:/Users/ramuv/AgenticAI/DAY9/.env.example)) and `credentials.json` (excluded via `.gitignore`).
  - **Google Colab (Days 1–6):** Add `GROQ_API_KEY` / `GOOGLE_API_KEY` to Colab Secrets and toggle **"Notebook access"** to **ON**.
  - **Local Runs:** Managed via the root `.env` (automatically discovered across all days via `python-dotenv`). Copy `.env.example` to `.env` and add your keys.
