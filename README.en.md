<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/header-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/header-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/header-en-dark.svg">
  <img src="docs/img/topo/header-en-light.svg" alt="Orquestra, a coding agent studio for Windows. Preview 0.3.0-alpha.5." width="100%">
</picture>

<sub>[Português](README.md) · **English**</sub>

**A Windows studio where chats, terminal, agents and Git worktrees live in the same project.**

<sub>[What you can do](#what-you-can-do) · [Token savings](#token-savings) · [Security](#security-and-privacy)</sub>

</div>

## What it is

You open a folder and work with local models or with the agent CLIs you already have installed. Each task that changes code runs in its own Git worktree. You compare the results and decide what to merge. Nothing is merged on its own.

It is a preview. There are limits and open validations. The app interface is also in Portuguese, so button names below are shown as they appear on screen.

![Orquestra start screen with projects on the left, Git actions and detected agents, in a test scenario](docs/img/inicio.png)

<sub>Screenshots use demo data. Model availability depends on your local installation.</sub>

## What you can do

| Starting point | Path |
| --- | --- |
| A folder, with or without Git | **Abrir pasta** (Open folder) → **Chat** |
| A GitHub repository | **GitHub** → sign in, pick repository and destination → **Clonar e abrir** (Clone and open) |
| An idea | **Novo projeto** (New project) creates a folder with a README. In **Fluxos** (Flows), describe the result |
| A CLI you already have | Open the project **Terminal**. **Ctrl + J** goes back to the chat |
| Parallel tasks | **Coordenar lote** (Coordinate batch), up to six tasks, in a repository with an initial commit |

Recognized agents: Claude Code (read), Codex (can write in the task worktree), GitHub Copilot (conversation), Antigravity (planning), Aider and OpenCode (with local Ollama). The chat uses llama.cpp, Ollama or LM Studio.

### Flows: one proposal, two readings and your decision

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/fluxo-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/fluxo-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/fluxo-en-dark.svg">
  <img src="docs/img/topo/fluxo-en-light.svg" alt="Flow in four steps: the implementer's proposal, a review of the criteria, a critique of the proposal and verdict, and your decision." width="100%">
</picture>

A failure can send the work back to the implementer, within the round limit you set. The flow works with text. Your approval unlocks the preparation of a Git batch, and you review the instructions before any CLI starts.

<details>
<summary><b>See the flow editor</b></summary>

![Flow editor with local models, suggestions and review cycle](docs/img/fluxos.png)

</details>

### Context you can inspect

- **Fixar** (Pin) keeps a decision in the context.
- **Ver contexto** (View context) shows the message before it is sent.
- **Memória** (Memory) is optional and retrieves up to two related excerpts from the same project. Private conversations are left out.

<details>
<summary><b>See the chat</b></summary>

![Chat with history, suggestions, memory controls and activity](docs/img/chat.png)

</details>

### Your way

**Preferências → Aparência** (**Ctrl + ,**) offers seven themes: Orquestra, Grafite, Aurora, Âmbar, Nebulosa, Marfim and Alto contraste (high contrast). The terminal can follow the theme or use its own palette.

<details>
<summary><b>See the themes</b></summary>

![Appearance preferences with seven themes, accent and density](docs/img/temas.png)

</details>

## Token savings

Orquestra builds a map of the code on your PC and sends it along with the request. The agent knows where to look and takes fewer search turns. The map uses no model and has at most 1,900 tokens. Lines that look like credentials are left out. It applies to Claude, Codex and Antigravity. Copilot does not receive the map.

| Claude Haiku, 22 Dec 2026 | Before | With the map | Difference |
| --- | ---: | ---: | ---: |
| Input tokens | 619,664 | 218,468 | -65% |
| Turns | 69 | 37 | -46% |
| Cost reported by the CLI | US$ 0.0314 | US$ 0.0219 | -30% |
| Median time | 11.0 s | 7.2 s | -35% |
| Correct answers | 12 of 12 | 12 of 12 | same |

**Limits of the measurement:** 6 questions, twice each, code reading only. On Codex, over 3 questions, input fell 61%, but only 9% outside the cache. Antigravity has not been measured yet. Do not take these numbers as a guarantee for your project.

## Security and privacy

- History stays on your PC, in SQLite, with the content protected by DPAPI. Private conversations stay in memory only, until you close the app.
- External agents send data to their providers and follow their own policies and costs.
- A Git worktree separates changes, but it **is not a sandbox**. Agents run with your account's privileges and can read logins saved in your profile. Use repositories and executables you trust.
- Credential filters are heuristic. Do not paste secrets into messages.

## Availability

Preview in development, with no public download. This page presents the project; the source code is private.
