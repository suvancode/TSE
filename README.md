<div align="center">

# 💻 Terminal Search Engine (TSE) & Web Admin Portal

### *Zero-Setup AI Terminal Assistant & Central Multi-Provider API Proxy*

```text
████████╗███████╗███████╗     ██████╗██╗     ██╗
╚══██╔══╝██╔════╝██╔════╝    ██╔════╝██║     ██║
   ██║   ███████╗█████╗      ██║     ██║     ██║
   ██║   ╚════██║██╔══╝      ██║     ██║     ██║
   ██║   ███████║███████╗    ╚██████╗███████╗██║
   ╚═╝   ╚══════╝╚══════╝     ╚═════╝╚══════╝╚═╝
```

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![PowerShell](https://img.shields.io/badge/Windows-PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](#-windows-powershell)
[![Bash](https://img.shields.io/badge/Linux%20%2F%20macOS-Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)](#-linux--macos-bash--zsh)
[![Next.js Version](https://img.shields.io/badge/Next.js-16.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![Supabase Database](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)

<br />

[Quick Start](#-quick-start--instant-terminal-ai-chat) •
[Architecture](#️-how-it-works) •
[Providers](#-supported-ai-providers--models) •
[Admin Portal](#️-web-admin-portal--proxy-dashboard) •
[Terminal Commands](#️-terminal-commands--controls) •
[Self-Hosting](#-self-hosting-the-portal) •
[Troubleshooting](#️-troubleshooting--faqs)

</div>

---

## 🌟 Overview

**Terminal Search Engine (TSE)** gives you an instant, zero-install AI assistant directly inside any Windows, Linux, or macOS terminal. Instead of storing API keys on client machines or maintaining local Python environments, lightweight shell scripts (`ask.ps1` and `ask.sh`) stream your prompts through a central **Next.js Proxy & Admin Portal** deployed on Vercel and backed by Supabase.

From one central dashboard—or directly from the terminal using `/switch` and `/password`—administrators can rotate API keys, switch active LLM providers on the fly, and monitor usage without ever touching client scripts.

---

## 🏗️ How It Works

```mermaid
flowchart LR
    subgraph Clients["Terminal Clients (Zero Install)"]
        W["Windows (ask.ps1)"]
        L["Linux / macOS (ask.sh)"]
    end

    subgraph Vercel["Next.js Portal & Proxy (Vercel)"]
        CHAT["/api/chat\nNormalizer & 4x Retry Engine"]
        ADMIN["/api/admin/config & stats\nBearer Auth"]
        UI["Admin Dashboard UI"]
    end

    DB[("Supabase\n(tse_config & logs)")]

    subgraph Providers["Upstream AI Providers"]
        G["Google Gemini"]
        GR["Groq"]
        O["OpenAI"]
        OR["OpenRouter"]
        A["Anthropic"]
    end

    W & L -->|"POST prompt"| CHAT
    W & L -->|"/switch & /password"| ADMIN
    UI --> ADMIN
    CHAT & ADMIN <--> DB
    CHAT -->|"Normalized Request"| Providers
```

---

## 💬 Quick Start — Instant Terminal AI Chat

Run the one-liner for your operating system. No cloning, Python installation, or local API keys required.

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
> **Why `bash -c "$(curl ...)"` on Linux/macOS?**
> Piping `curl | bash` occupies Bash's `stdin` with the script stream, which causes interactive `read` prompts (`You >`) to hit EOF immediately. Evaluating the fetched script with `bash -c` keeps your keyboard `stdin` intact.

---

## 🤖 Supported AI Providers & Models

Switch between five major LLM backends centrally at any time—the terminal client receives a normalized response format regardless of which upstream provider is active.

| Option | Provider | Provider ID | Default Model | Notes |
| :---: | :--- | :--- | :--- | :--- |
| `1` | **Google Gemini** | `gemini` | `gemini-flash-lite-latest` | Free tier friendly, fast responses |
| `2` | **Groq** | `groq` | `llama-3.3-70b-versatile` | Ultra-low-latency inference |
| `3` | **OpenAI (ChatGPT)** | `openai` | `gpt-4o-mini` | Reliable general-purpose model |
| `4` | **OpenRouter** | `openrouter` | `google/gemini-flash-lite-latest` | Multi-model gateway |
| `5` | **Anthropic (Claude)** | `anthropic` | `claude-3-5-sonnet-20241022` | Strong reasoning & coding |

---

## 🖥️ Web Admin Portal & Proxy Dashboard

The terminal clients communicate with a Next.js web application deployed on Vercel and backed by Supabase:

| Resource | Details |
| :--- | :--- |
| **Production URL** | [https://portal-olive-ten.vercel.app](https://portal-olive-ten.vercel.app) |
| **Default Passcode** | `admin123` *(change via the portal or `/password` in terminal)* |

### ✨ Key Portal Features

| Feature | Description |
| :--- | :--- |
| **Central Key Management** | Update API keys once in the portal; every terminal user immediately uses the new key without script updates. |
| **Central Model Switching** | Toggle the active provider and model name globally from the dashboard or via `/switch`. |
| **API Normalisation** | Translates OpenAI, Groq, OpenRouter, and Anthropic responses into a unified format so terminal scripts never break. |
| **Server-Side Key Shield** | Upstream API keys live strictly in Supabase/Vercel and are never transmitted to terminal clients. |
| **Auto-Retry Engine** | Intercepts `429` (Rate Limit) and `503` (Server Busy) responses, retrying up to **4 times** with exponential backoff (`1500ms * 2^attempt`) plus random jitter. |

---

## ⚙️ Terminal Commands & Controls

Inside the interactive `You >` prompt, you have built-in commands to control both your session and the central proxy.

### 1. Switch Provider & Model (`/switch`)

Type `/switch` at the prompt and authenticate with your admin passcode:

```text
You > /switch
  [Auth] Enter Admin Passcode: ********

  ┌─── Select AI Provider ───┐
  │ 1. Google Gemini (Free)  │
  │ 2. Groq (Ultra-fast)     │
  │ 3. OpenAI (ChatGPT)      │
  │ 4. OpenRouter            │
  │ 5. Anthropic (Claude)    │
  └──────────────────────────┘
  Choose option (1-5): 2
```

### 2. Change Admin Passcode (`/password`)

Type `/password` to verify your current passcode and update `admin_password` centrally in Supabase:

```text
You > /password
```

### 3. Exit & Clean Up (`exit`, `quit`, `q`, `bye`)

Typing `exit` (or `quit`, `q`, `bye`) cleanly ends the session. On Windows PowerShell, TSE also prints ready-to-paste commands to clear your PowerShell session and PSReadLine command history.

### 4. Pre-Configure via Environment Variables

You can pass `ADMIN_PASS` and `SET_PROVIDER` at startup (or store `admin_password=` in `~/.tse/.env` on Windows/Linux) to skip interactive prompts:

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

## 🚀 Self-Hosting the Portal

Want to run your own private proxy and dashboard?

1. **Clone & install dependencies:**
   ```bash
   git clone https://github.com/adityasing9/TSE.git
   cd TSE/portal
   npm install
   ```
2. **Configure environment variables** (in `.env.local` or Vercel Project Settings):
   ```env
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
   # Optional fallback if service role key is not set:
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```
3. **Run locally or deploy to Vercel:**
   ```bash
   npm run dev
   ```

### 🔌 Portal API Endpoints

| Endpoint | Method | Auth | Purpose |
| :--- | :---: | :---: | :--- |
| `/api/chat` | `POST` | Public *(Proxy)* | Forwards normalized prompts to the active provider with retry backoff |
| `/api/admin/config` | `GET` / `POST` | `Bearer <passcode>` | Reads or updates active provider, model, API keys, and `admin_password` |
| `/api/admin/stats` | `GET` | `Bearer <passcode>` | Fetches request logs and live proxy usage statistics |

---

## 📂 Project Structure

<details open>
<summary>View repository layout</summary>

```text
TSE/
├── ask.ps1                          # Instant Windows PowerShell AI Chat client
├── ask.sh                           # Instant Linux / macOS Bash AI Chat client
├── portal/                          # Next.js Web Admin Portal & API Proxy
│   ├── package.json
│   └── src/
│       ├── lib/
│       │   └── supabase.ts          # Supabase client initialization
│       └── app/
│           ├── api/
│           │   ├── chat/route.ts    # Multi-provider proxy & retry engine
│           │   └── admin/
│           │       ├── config/route.ts # Central config & password API
│           │       └── stats/route.ts  # Usage stats API
│           ├── page.tsx             # Admin dashboard UI
│           ├── layout.tsx
│           └── globals.css
├── tests/                           # Test suite
├── CHANGELOG.md                     # Version history
├── CONTRIBUTING.md                  # Contribution guidelines
├── CODE_OF_CONDUCT.md               # Community standards
├── SECURITY.md                      # Security policy
└── LICENSE                          # MIT License
```

</details>

---

## 🛠️ Troubleshooting & FAQs

| Issue | Likely Cause | Solution |
| :--- | :--- | :--- |
| **`Invalid admin credentials` / `401 Unauthorized`** | Wrong passcode, or the backing Supabase project is paused (`INACTIVE`). | Verify your passcode in `tse_config` (`admin_password`), and ensure your Supabase project is active/unpaused. |
| **`402 Payment Required` *(OpenRouter)*** | Your OpenRouter account has no credits. | Switch to Gemini via `/switch` → option `1` or the Admin Portal. |
| **`404 Model Not Found`** | Deprecated or misspelled model ID. | Check the provider's model catalog or re-select a default via `/switch`. |
| **`429` / `503` Upstream Errors** | Rate limit hit or upstream API overloaded. | The Vercel proxy automatically retries up to 4 times with exponential backoff + jitter. |
| **Linux script exits with no output** | Using `curl ... \| bash` instead of `bash -c "$(curl ...)"`. | Use `bash -c "$(curl -sL https://tinyurl.com/tse-lx)"` so `stdin` stays attached to your terminal. |

---

## 🤝 Contributing & Security

* Contributions are welcome! Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) before opening a pull request.
* To report a vulnerability, see [`SECURITY.md`](SECURITY.md).
* Release notes are tracked in [`CHANGELOG.md`](CHANGELOG.md).

<div align="center">

---

## ⚖️ License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full details.

</div>
