<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/partitura-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/partitura-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/partitura-en-dark.svg">
  <img src="docs/img/topo/partitura-en-light.svg" alt="Orquestra. A staff with five lines, one per branch. Notes go through proposal, review and critique and reach your decision. Whatever fails is repeated." width="100%">
</picture>

**A Windows app that puts several coding agents to work on the same project.**

Each task runs in its own Git worktree. You compare what each agent did and decide what gets in.

### [⬇ Download for Windows](https://github.com/yStaruck/orquestra/releases/latest)

<sub>Free preview · Windows 10 and 11 · no account, no telemetry</sub>

[Pick a path](#pick-a-path) · [Install](#install) · [What to expect](#what-to-expect-today) · [Security](#security) · [Português](README.md)

</div>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/img/estudio/inicio-dark.webp">
  <img src="docs/img/estudio/passeio.webp" alt="A tour of Orquestra: home, team, flows and preferences, each in a different theme. Sample data." width="100%">
</picture>

## Pick a path

Tap one to see the screen. The app interface is in Portuguese.

<details open>
<summary><b>Ask the team</b></summary>

Each member has a name, a role and an agent. The **Maestro** splits the request, everyone answers at once and it merges the result. Use **@Name** to call just one, cross-check answers, or leave a request repeating. If one account runs out of quota, another takes over with a click.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-equipe-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-equipe-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/equipe-dark.webp">
  <img src="docs/img/estudio/equipe-light.webp" alt="The team answering a request: Reviewer, Security and Tests, each with its own part. Account quotas and PC usage on the right." width="100%">
</picture>

</details>

<details>
<summary><b>Talk to a local model</b></summary>

In the Local tab, the conversation runs on your PC and works offline. Pin a decision, search conversations with **Ctrl + K**, or turn the question into a flow.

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

Up to six tasks at once, each in its own Git worktree. You review, comment on lines and decide: commit or open a draft PR with a button.

| Agent | What it does here |
| --- | --- |
| Codex | writes in the task worktree |
| Claude Code | writes in the task worktree; if you allow it, runs tests and commands, one request at a time |
| GitHub Copilot | answers the text you send, without opening the project |
| Antigravity | reads the project and plans |
| OpenCode | reads the project with a local Ollama model, without changing files |
| Aider | answers with a local Ollama model, without changing files |

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-inicio-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-inicio-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/inicio-dark.webp">
  <img src="docs/img/estudio/inicio-light.webp" alt="Home with three paths: talk about a project, new task and split between agents." width="100%">
</picture>

</details>

<details>
<summary><b>Use it from elsewhere</b></summary>

- **From another agent:** Claude Code and Codex, opened outside the app, can consult your team over MCP. It only reads the folder they were opened in.
- **From your phone:** follow and start tasks in the browser, paired by QR code. It stays off until you turn it on and opens no port to the internet.

</details>

<details>
<summary><b>Make it yours</b></summary>

Seven themes, accent color, a terminal palette of its own and text size with **Ctrl +** and **Ctrl −**. Can't find a setting? Search in **Preferências** (**Ctrl + ,**).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/preferencias-dark.webp">
  <img src="docs/img/estudio/preferencias-light.webp" alt="Preferences with settings search and seven themes." width="100%">
</picture>

</details>

## Install

1. Download the installer from [Releases](https://github.com/yStaruck/orquestra/releases/latest). It installs for your user only, no administrator needed.
2. The installer is **not digitally signed yet**, so Windows may warn you. Check the SHA-256 published with it before continuing.
3. To use agents, install and sign in to at least one: Claude Code, Codex or Antigravity. For local models, Ollama. Git is needed for tasks that change code.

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
- On Windows, Codex can read files outside the project. The app tells you on screen.
- A possible secret in the changes blocks delivery.
- A Git worktree separates changes, but it **is not a sandbox**: agents run with your account. Use projects and programs you trust.

## Availability

Free preview, still being tested: phone access and one-button PRs need more real use. Found a problem? [Tell us here](https://github.com/yStaruck/orquestra/issues). The code is private, and use follows the [agreement](EULA.txt) (in Portuguese).
