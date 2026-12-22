<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/partitura-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/partitura-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/partitura-en-dark.svg">
  <img src="docs/img/topo/partitura-en-light.svg" alt="Orquestra. A staff with five lines, one per branch. Notes go through proposal, review and critique and reach your decision. Whatever fails is repeated." width="100%">
</picture>

**A Windows studio where conversations, terminal, agents and branches live in the same project.**

[Pick a path](#pick-a-path) · [Savings](#token-savings) · [Security](#security) · [Português](README.md)

</div>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/img/estudio/inicio-dark.webp">
  <img src="docs/img/estudio/passeio.webp" alt="A tour of Orquestra: home, chat, flows and preferences, each in a different theme. Sample data." width="100%">
</picture>

## Pick a path

Tap one to see the screen. The app interface is in Portuguese.

<details>
<summary><b>Talk about a project</b></summary>

Open a folder and ask. With a local model it works offline. Pin a decision, search conversations with **Ctrl + K**, or turn the question into a flow.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-chat-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-chat-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/chat-dark.webp">
  <img src="docs/img/estudio/chat-light.webp" alt="Chat with conversation search, code with a copy button and actions on each answer." width="100%">
</picture>

</details>

<details>
<summary><b>Refine an idea in Fluxos (flows)</b></summary>

One agent proposes, another reviews, a third critiques. Whatever fails goes back, within the round limit you set. Nothing moves without your approval.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-fluxos-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-fluxos-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/fluxos-dark.webp">
  <img src="docs/img/estudio/fluxos-light.webp" alt="Flows with history on the left, the proposal in the center and each review step on the right." width="100%">
</picture>

</details>

<details>
<summary><b>Split work between agents</b></summary>

Up to six tasks at once, each in its own Git worktree. You compare the results and decide what to merge.

| Agent | What it does here |
| --- | --- |
| Codex | writes in the task worktree |
| Claude Code | reads and analyzes |
| GitHub Copilot | chats |
| Antigravity | plans |
| Aider and OpenCode | use local Ollama models |

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-inicio-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-inicio-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/inicio-dark.webp">
  <img src="docs/img/estudio/inicio-light.webp" alt="Home with three paths: talk about a project, new task and split between agents." width="100%">
</picture>

</details>

<details>
<summary><b>Make it yours</b></summary>

Seven themes, accent color, a terminal palette of its own and text size with **Ctrl +** and **Ctrl −**. Can't find a setting? Search in **Preferências** (**Ctrl + ,**).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/preferencias-dark.webp">
  <img src="docs/img/estudio/preferencias-light.webp" alt="Preferences with settings search and seven themes." width="100%">
</picture>

</details>

## Token savings

Orquestra builds a map of the code on your PC and sends it with the request. The agent searches less.

| Claude Haiku | Without the map | With the map | |
| --- | ---: | ---: | ---: |
| Input tokens | 619,664 | 218,468 | **−65%** |
| Reported cost | US$ 0.0314 | US$ 0.0219 | **−30%** |
| Median time | 11.0 s | 7.2 s | **−35%** |
| Correct answers | 12 of 12 | 12 of 12 | same |

That is only 6 reading questions, asked twice. Your project may differ.

## Security

- History stays on your PC, protected by Windows. Private conversations are gone when you close the app.
- External agents send data to their providers and may charge you.
- A Git worktree separates changes, but it **is not a sandbox**: agents run with your account. Use projects and programs you trust.

## Availability

Preview in development, with no public download. This page shows the project; the code is private.
