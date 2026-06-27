# Claude + GitHub Integration using MCP (Model Context Protocol)

> Automate GitHub workflows — push code, create commits, open pull requests, and deploy live apps — using natural language prompts in Claude Desktop.

---

## 🚀 Live Demo

Portfolio deployed via this project: [yuvarajBalasubramani.github.io/my-portfolio](https://yuvarajBalasubramani.github.io/my-portfolio)

---

## 📌 Project Overview

This project integrates **Claude AI** with **GitHub** using Anthropic's **Model Context Protocol (MCP)** — a standardized protocol that allows AI models to call external tools and APIs.

Instead of running `git push` manually in a terminal, you simply type a natural language instruction like:

> *"Push index.html to my repo yuvarajBalasubramani/my-portfolio on the main branch"*

Claude understands the intent, selects the right GitHub tool, authenticates via your Personal Access Token, and executes the action — all in seconds.

---

## 🏗️ Architecture

```
You (natural language prompt)
        ↓
Claude Desktop (AI engine + MCP client)
        ↓  [MCP Protocol / JSON-RPC]
GitHub MCP Server (npx @modelcontextprotocol/server-github)
        ↓  [HTTPS + Personal Access Token]
GitHub REST API (api.github.com)
        ↓
Repository → Commit → GitHub Actions → Live Deployment
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| AI Model | Claude (Anthropic) |
| Integration Protocol | MCP (Model Context Protocol) |
| MCP Server | @modelcontextprotocol/server-github |
| Runtime | Node.js + npx |
| Version Control | GitHub REST API v3 |
| CI/CD | GitHub Actions |
| Deployment | GitHub Pages |
| Auth | GitHub Personal Access Token |

---

## ✅ Features

- **Push code** — Create or update files in any repo via natural language
- **Commit** — Auto-generates commit messages or uses your custom ones
- **Branch management** — Create and switch branches on command
- **Pull requests** — Open PRs between branches with title and description
- **Issue tracking** — Create and label GitHub issues
- **Auto-deploy** — Pushes trigger GitHub Actions → live site updates automatically

---

## 🛠️ Setup Guide

### Prerequisites
- Claude Desktop installed
- Node.js v18 or higher

### Step 1 — Generate a GitHub Personal Access Token

1. Go to GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic)
2. Click **Generate new token (classic)**
3. Select scopes: `repo`, `workflow`, `read:org`, `gist`
4. Copy the token

### Step 2 — Configure Claude Desktop

Open `%APPDATA%\Claude\claude_desktop_config.json` (Windows) or `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) and add:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "YOUR_TOKEN_HERE"
      }
    }
  }
}
```

### Step 3 — Restart Claude Desktop

Fully quit and reopen Claude Desktop. Look for the 🔨 hammer icon in the chat bar — GitHub tools will be listed there.

---

## 💬 Example Prompts

```
# Push a file
"Create a file called index.html with a Hello World heading 
and push it to yuvarajBalasubramani/my-portfolio on main branch"

# Create a branch
"Create a new branch called feature/about-page in my repo my-portfolio"

# Open a pull request
"Open a pull request from feature/about-page to main in my-portfolio 
with title 'Add about page'"

# Create an issue
"Create an issue titled 'Fix mobile layout' in my-portfolio 
with label bug"

# List repos
"List all my GitHub repositories"
```

---

## 📁 Project Structure

```
my-portfolio/
├── index.html          # Portfolio homepage (pushed via Claude MCP)
├── README.md           # This file
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Actions for auto-deployment
```

---

## 🔄 GitHub Actions — Auto Deploy

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

Every time Claude pushes code to `main`, this workflow runs and the live site updates within ~30 seconds.

---

## 🔐 Security Notes

- Never commit your Personal Access Token to any repository
- Set token expiry (90 days recommended) and rotate regularly
- Use fine-grained tokens with minimum required permissions for production use

---

## 📚 What I Learned

- How MCP (Model Context Protocol) works as a bridge between AI models and external tools
- GitHub REST API authentication and file operations
- Configuring CI/CD pipelines with GitHub Actions
- AI-driven developer workflow automation
- JSON-RPC protocol and tool calling in LLM systems

---

## 👤 Author

**Yuvaraj Balasubramani**
B.Tech Information Technology
Kongu Engineering College, Perundurai

GitHub: [@yuvarajBalasubramani](https://github.com/yuvarajBalasubramani)

---

## 📄 License

MIT License — feel free to fork and adapt this setup for your own projects.

---

> Built as part of exploring AI-powered developer tooling using Anthropic's Model Context Protocol (MCP) — June 2026
