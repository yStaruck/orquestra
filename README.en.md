<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/partitura-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/partitura-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/partitura-en-dark.svg">
  <img src="docs/img/topo/partitura-en-light.svg" alt="Orquestra. A staff with five lines, one per branch. Notes go through proposal, review and critique and reach your decision. Whatever fails is repeated." width="100%">
</picture>

**A Windows app that puts several coding agents to work on the same project.**

Each task runs in its own Git worktree. You compare what each agent did and decide what gets in.

[Pick a path](#pick-a-path) · [What to expect](#what-to-expect-today) · [Security](#security) · [Português](README.md)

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
| Claude Code | reads the project and analyzes |
| GitHub Copilot | answers the text you send, without opening the project |
| Antigravity | reads the project and plans |
| Aider and OpenCode | suggest code with local Ollama models, without changing files |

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

## What to expect today

We tried three tasks on a test project: fixing a bug, building a feature across three files with three agents, and reviewing faulty code.

- Codex and Copilot split the work well. The merged result passed every test, after two fixes requested by a person.
- The local model explains code and helps with simple tasks, but it got its share of the feature wrong and was not reliable as a reviewer.
- One date bug got past the agents and only a test caught it. **Run your project's tests before accepting.**

## Token savings

The app builds a map of the code on your PC and sends it with the request, so the agent searches less. Across 6 reading questions asked twice to Claude Haiku, input tokens fell 65% and cost fell 30%, with the same 12 correct answers. Your project may differ.

## Security

- History stays on your PC, protected by Windows. Private conversations are gone when you close the app.
- External agents send data to their providers and may charge you.
- A Git worktree separates changes, but it **is not a sandbox**: agents run with your account. Use projects and programs you trust.

## Availability

Preview in development, with no public download. This page shows the project; the code is private.
