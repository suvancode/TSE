<div align="center">

# 💻 Terminal Search Engine (TSE) & Web Admin Portal

*The Ultimate AI-Powered Terminal Assistant & Central API Proxy*

```text
████████╗███████╗███████╗     ██████╗██╗     ██╗
╚══██╔══╝██╔════╝██╔════╝    ██╔════╝██║     ██║
   ██║   ███████╗█████╗      ██║     ██║     ██║
   ██║   ╚════██║██╔══╝      ██║     ██║     ██║
   ██║   ███████║███████╗    ╚██████╗███████╗██║
   ╚═╝   ╚══════╝╚══════╝     ╚═════╝╚══════╝╚═╝
```

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Python Version](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Next.js Version](https://img.shields.io/badge/Next.js-16.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![Supabase Database](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

<br />

[Quick Start](#-quick-start--instant-terminal-ai-chat) •
[Admin Portal](#️-web-admin-portal--proxy-dashboard) •
[Terminal Commands](#️-switch-settings--passcode-from-terminal) •
[Architecture](#-project-architecture) •
[Troubleshooting](#️-troubleshooting--faqs)

</div>

---

**TSE** is an AI-powered terminal assistant and study preparation utility. It provides mark-targeted theoretical answers, dynamic multiple-choice quizzes, local subject leaderboards, Leitner-system spaced repetition flashcards, high-yield revision sheets, and local PDF document RAG search.

Additionally, a central **Next.js Web Admin Portal** hosted on Vercel acts as a secure, rate-limiting API proxy—allowing zero-setup terminal commands to query models globally while keeping your API keys protected on the server.

---

## 💬 Quick Start — Instant Terminal AI Chat

Want an AI assistant right in your terminal with **zero installation**? Run the one-liner for your operating system:

### 🪟 Windows (PowerShell)

```powershell
irm https://tinyurl.com/tseai | iex
```

<details>
<summary>🔗 Fallback URL (if TinyURL is blocked)</summary>

```powershell
irm https://raw.githubusercontent.com/adityasing9/TSE/master/ask.ps1 | iex
```

</details>

### 🐧 Linux / 🍎 macOS (Bash / Zsh)

```bash
bash -c "$(curl -sL https://tinyurl.com/tse-lx)"
```

<details>
<summary>🔗 Fallback URL (if TinyURL is blocked)</summary>

```bash
bash -c "$(curl -sL https://raw.githubusercontent.com/adityasing9/TSE/master/ask.sh)"
```

</details>

> [!NOTE]
> **Zero Configuration Required:** You do not need to clone the repository, install Python, or configure any API keys locally. The commands connect directly to your Vercel Proxy backend, which securely forwards requests to the active AI provider.

---

## 🖥️ Web Admin Portal & Proxy Dashboard

The instant terminal commands connect to a Next.js web application deployed on Vercel and backed by a Supabase relational database:

| Resource | Details |
| :--- | :--- |
| **Production URL** | [https://portal-olive-ten.vercel.app](https://portal-olive-ten.vercel.app) |
| **Access Passcode** | `admin123` *(by default, or ask your admin)* |

### ✨ Key Portal Features

| Feature | Description |
| :--- | :--- |
| **Central Key Management** | Update API keys in one place (Vercel / Supabase). All terminal users immediately use the new key without script updates. |
| **Central Model Switching** | Toggle the active AI provider and model name via the web interface. |
| **API Normalisation** | Standardizes outputs from all backends into the Gemini format so PowerShell/Bash scripts never break when switching providers. |
| **Vulnerable Key Shield** | API keys remain on the server and are never exposed to terminal clients. |
| **Auto-Retry Engine** | Intercepts `429` (Rate Limit) and `503` (Server Busy) responses, retrying up to 4 times with **exponential backoff and random jitter**. |

---

## ⚙️ Switch Settings & Passcode from Terminal

While you can manage keys from the Web Admin Portal, you can also switch the active provider/model or update the admin passcode **directly from your terminal**.

### 1. Interactive Switch Menu

While chatting at the terminal prompt (`You >`), type:

```text
You > /switch
```

This opens an interactive provider menu:

```text
  ┌─── Select AI Provider ───┐
  │ 1. Google Gemini (Free)  │
  │ 2. Groq (Ultra-fast)     │
  │ 3. OpenAI (ChatGPT)      │
  │ 4. OpenRouter            │
  │ 5. Anthropic (Claude)    │
  └──────────────────────────┘
  Choose option (1-5): 2
```

### 2. Change Admin Passcode Centrally

To update your Vercel/Supabase admin passcode directly from the terminal prompt, type:

```text
You > /password
```

You will be prompted for your current passcode, authorized, and able to save a new passcode centrally.

### 3. Switch via Environment Variables at Startup

* **Windows (PowerShell):**
  ```powershell
  $env:ADMIN_PASS="admin123"; $env:SET_PROVIDER="groq"; irm https://tinyurl.com/tseai | iex
  ```
  <details>
  <summary>🔗 Fallback URL (raw.githubusercontent.com)</summary>

  ```powershell
  $env:ADMIN_PASS="admin123"; $env:SET_PROVIDER="groq"; irm https://raw.githubusercontent.com/adityasing9/TSE/master/ask.ps1 | iex
  ```

  </details>

* **Linux / macOS (Bash):**
  ```bash
  ADMIN_PASS="admin123" SET_PROVIDER="groq" bash -c "$(curl -sL https://tinyurl.com/tse-lx)"
  ```
  <details>
  <summary>🔗 Fallback URL (raw.githubusercontent.com)</summary>

  ```bash
  ADMIN_PASS="admin123" SET_PROVIDER="groq" bash -c "$(curl -sL https://raw.githubusercontent.com/adityasing9/TSE/master/ask.sh)"
  ```

  </details>

---

## 📂 Project Architecture

<details open>
<summary>View directory structure</summary>

```text
TSE/
├── ask.ps1                  # Instant Windows AI Chat script
├── ask.sh                   # Instant macOS/Linux AI Chat script
├── install.ps1              # PowerShell PATH installer (Windows)
├── pyproject.toml           # Python package manifests & metadata
├── setup.py                 # Package setup configuration
├── tests/                   # Pytest test suite
│   ├── test_ai.py
│   ├── test_config.py
│   ├── test_database.py
│   ├── test_formatter.py
│   └── test_pdf.py
│
├── portal/                  # Next.js Web Admin Portal & Proxy API
│   └── src/
│       ├── lib/
│       │   └── supabase.ts  # Supabase client helper
│       └── app/
│           ├── api/
│           │   ├── chat/    # Proxy endpoint (with retry backoff)
│           │   └── admin/
│           │       ├── config/ # Update API keys / provider
│           │       └── stats/  # Live usage stats logs
│           ├── page.tsx     # Cyberpunk admin dashboard page
│           ├── layout.tsx
│           └── globals.css  # CSS tokens & visual stylesheet
│
└── tse/                     # Python CLI Package Root
    ├── __init__.py
    ├── main.py              # CLI Typer Command Router
    ├── config.py            # .env Settings Loader & Mutator
    ├── database.py          # MySQL / SQLite Dual-Engine Repository
    ├── ai/
    │   ├── client.py        # Gemini, OpenRouter & Ollama Clients
    │   ├── engine.py        # Prompt compiler & JSON schema parsers
    │   └── modes.py         # Marks-based response templates
    ├── pdf/
    │   ├── processor.py     # PDF Page Chunker (PyMuPDF)
    │   ├── embeddings.py    # Embeddings Encoder (SentenceTransformers)
    │   └── search.py        # Vector Index Search (FAISS)
    ├── formatter/
    │   ├── text.py          # Rich Terminal Visualizers & Theme Tokens
    │   └── export.py        # Word DOCX & PDF Document Exporters
    └── utils/
        ├── logger.py        # File-based logger (~/.tse/tse.log)
        └── helpers.py       # Spaced-repetition scheduling helpers
```

</details>

---

## 🛠️ Troubleshooting & FAQs

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| **402 Payment Required** *(OpenRouter)* | Your account has no credits. | Switch to free Gemini: `tse settings set provider "gemini"` |
| **404 Model Not Found** *(OpenRouter)* | Model name misspelled. | Verify model name at [openrouter.ai/models](https://openrouter.ai/models) |
| **503 Server Overloaded** *(Gemini)* | API server is temporarily busy. | The Vercel proxy retries automatically. If running local CLI, wait 10s and retry. |

---

<div align="center">

## ⚖️ License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

</div>
