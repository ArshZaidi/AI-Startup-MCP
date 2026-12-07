<div align="center">

# 🚀 AI Startup MCP

**An AI-powered Model Context Protocol (MCP) server for startup validation, competitor analysis, pricing strategy, and landing page audits.**

[![PyPI version](https://img.shields.io/pypi/v/ai-startup-mcp?style=flat-square&color=blue)](https://pypi.org/project/ai-startup-mcp/)
[![PyPI downloads](https://img.shields.io/pypi/dm/ai-startup-mcp?style=flat-square&color=teal)](https://pypi.org/project/ai-startup-mcp/)
[![GitHub stars](https://img.shields.io/github/stars/ArshZaidi/AI-Startup-MCP?style=flat-square&color=gold)](https://github.com/ArshZaidi/AI-Startup-MCP/stargazers)
[![GitHub license](https://img.shields.io/github/license/ArshZaidi/AI-Startup-MCP?style=flat-square&color=green)](https://github.com/ArshZaidi/AI-Startup-MCP/blob/main/LICENSE)
[![Latest commit](https://img.shields.io/github/last-commit/ArshZaidi/AI-Startup-MCP?style=flat-square&color=purple)](https://github.com/ArshZaidi/AI-Startup-MCP/commits/main)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![MCP](https://img.shields.io/badge/Protocol-Model%20Context%20Protocol-000000?style=flat-square)](https://modelcontextprotocol.io/)
[![FastMCP](https://img.shields.io/badge/Framework-FastMCP-009688?style=flat-square)](https://github.com/jlowin/fastmcp)
[![Groq](https://img.shields.io/badge/Inference-Groq%20API-F55036?style=flat-square)](https://groq.com/)
[![Llama 3.3](https://img.shields.io/badge/Model-Llama%203.3%2070B-0467DF?style=flat-square&logo=meta&logoColor=white)](https://ai.meta.com/)

</div>

---

## Overview

**AI Startup MCP** brings structured startup advisory capabilities directly into MCP-compatible AI assistants such as Claude Desktop, Cursor, and Cline. Built on **FastMCP** over **STDIO transport** and powered by **Llama 3.3 70B** via the **Groq API**, it equips founders, builders, and product teams with seven specialized tools to validate ideas, evaluate competitors, structure pricing, audit landing pages, and generate VC-style assessments through natural language.

> **Note:** All analyses and reports are synthesized by the configured LLM using your prompts and inputs—this server does not perform live web scraping or real-time internet crawling.

---

## Features

| Tool | Purpose | Key Outputs |
| :--- | :--- | :--- |
| 💡 **Startup Idea Validation** | Evaluates core concept viability | Market demand assessment, feasibility, key risks, and growth potential |
| 🏁 **Competitor Analysis** | Maps the competitive landscape | Comparable products, market positioning, and differentiation opportunities |
| 💰 **Pricing Suggestions** | Designs monetization strategies | Pricing tiers, revenue models, and positioning recommendations |
| 🌐 **Landing Page Audit** | Reviews page copy and conversion flow | Messaging clarity, UX improvements, SEO considerations, and CRO feedback |
| 🧩 **Feature Suggestions** | Expands product scope and roadmap | High-impact feature ideas, MVP priorities, and iterative improvements |
| 📊 **Investor's POV** | Simulates venture capital evaluation | Pitch strengths, potential red flags, scalability, and defensibility review |
| 📑 **All-in-One Report** | Synthesizes a complete startup brief | End-to-end evaluation combining validation, competition, pricing, and investor outlook |

---

## Tech Stack

- **Language:** Python 3.10+
- **Protocol:** Model Context Protocol (MCP) over STDIO transport
- **Server Framework:** FastMCP
- **LLM Inference:** Groq API (`llama-3.3-70b-versatile` / Llama 3.3 70B)

---

## Installation

Install the package directly from PyPI:

```bash
pip install ai-startup-mcp
```

> **Prerequisites:** Python **3.10 or higher** and a valid **Groq API key** (available at [console.groq.com](https://console.groq.com/)).

---

## API Key Configuration

Set your `GROQ_API_KEY` environment variable before running the server:

### Windows (PowerShell)
```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

### Windows (Command Prompt)
```cmd
set GROQ_API_KEY=your_groq_api_key
```

### macOS / Linux
```bash
export GROQ_API_KEY="your_groq_api_key"
```

---

## Claude Desktop Setup

Add `ai-startup-mcp` to your Claude Desktop configuration file:

- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "ai-startup-mcp": {
      "command": "ai-startup-mcp",
      "args": [],
      "env": {
        "GROQ_API_KEY": "your_groq_api_key"
      }
    }
  }
}
```

Fully quit and restart Claude Desktop after saving the file. Once connected, the seven tools will appear under your MCP connectors.

---

## Usage

### Running Standalone (STDIO)

To verify your installation or connect via a custom MCP client:

```bash
ai-startup-mcp
```

### Example Prompt in Claude Desktop or Cursor

Once configured in your MCP client, prompt naturally—the assistant will automatically invoke the appropriate tools:

```text
Evaluate my AI-powered study planner startup for university students.
Generate a complete startup report including:
- Competitor analysis and positioning
- Freemium and subscription pricing suggestions
- Landing page messaging audit
- Investor's perspective on scalability and risks
```

---

## Security & API Key Handling

- **Bring Your Own Key (BYOK):** This server requires your own Groq API key; no keys are bundled or stored in the package.
- **Keep Credentials Private:** Always pass `GROQ_API_KEY` via environment variables or local client configuration files (`claude_desktop_config.json`).
- **Never Commit Secrets:** If contributing locally, ensure `.env` files or local config files containing API keys are excluded from version control.

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome:

1. Fork the repository on [GitHub](https://github.com/ArshZaidi/AI-Startup-MCP).
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -m "Add your feature"`).
4. Push to your branch (`git push origin feature/your-feature`) and open a Pull Request.

---

## Author & Links

**Arsh Raza Zaidi**

- **GitHub Repository:** [github.com/ArshZaidi/AI-Startup-MCP](https://github.com/ArshZaidi/AI-Startup-MCP)
- **PyPI Package:** [pypi.org/project/ai-startup-mcp](https://pypi.org/project/ai-startup-mcp/)
- **Issue Tracker:** [github.com/ArshZaidi/AI-Startup-MCP/issues](https://github.com/ArshZaidi/AI-Startup-MCP/issues)
- **License:** [MIT License](https://github.com/ArshZaidi/AI-Startup-MCP/blob/main/LICENSE)
