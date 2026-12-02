<p align="center">
  <img src="https://raw.githubusercontent.com/orthex-code/orthex/main/public/images/landing/orthex-mark.svg" width="96" height="96" alt="Orthex">
</p>

<h1 align="center">Orthex</h1>

<p align="center">
  A bring-your-own-key AI coding agent with an orange CRT terminal.<br>
  Run it as a CLI, as an MCP server, or as a Windows desktop app.
</p>

<p align="center">
  <a href="https://orthex.xyz"><b>Website</b></a> ·
  <a href="https://github.com/orthex-code/orthex"><b>Repository</b></a> ·
  <a href="https://www.npmjs.com/package/orthex-code"><b>npm</b></a> ·
  <a href="https://github.com/orthex-code/orthex/releases/latest"><b>Download for Windows</b></a>
</p>

---

**What it does:** reads, edits and tests your project with your own model key (Anthropic, OpenAI, Google, OpenRouter or a local Ollama model). Keys stay on your machine. Access is for $ORTHEX holders on Robinhood Chain, checked with one wallet signature: no gas, no approval.

```bash
npm install -g orthex-code
cd your-project
orthex
```

Use it inside Claude Code, Cursor or Claude Desktop as an MCP server:

```bash
claude mcp add orthex -- npx -y orthex-code mcp
```

The code lives in the [orthex-code](https://github.com/orthex-code) organization.
