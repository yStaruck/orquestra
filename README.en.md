<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/partitura-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/partitura-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/partitura-en-dark.svg">
  <img src="docs/img/topo/partitura-en-light.svg" alt="Orquestra. A staff with five lines, one per branch. Notes go through proposal, review and critique and reach your decision. Whatever fails is repeated." width="100%">
</picture>

**Several coding agents on the same project. You decide what gets in.**

A Windows app that uses the accounts you already have.

### [Download for Windows](https://github.com/yStaruck/orquestra/releases/latest)

<sub>Free preview · Windows 10 and 11 · no Orquestra account and no telemetry · interface in Portuguese</sub>

[What you can do](#what-you-can-do) · [Install](#install) · [What to expect](#what-to-expect) · [Security](#security) · [Português](README.md)

</div>

## What you can do

### Ask a team

Claude, Codex, Antigravity and a model on your PC read the project and answer side by side, without changing anything. The **Maestro** splits the request, **@Name** calls just one, and the answers can check each other or become a single one.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-equipe-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-equipe-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/equipe-dark.webp">
  <img src="docs/img/estudio/equipe-light.webp" alt="A team answering a request: Reviewer, Security and Tests, each with its own part. On the right, account quotas, goals and PC usage." width="100%">
</picture>

### Set a goal and a limit

Say what must be ready and how to check it: a command such as `npm test`, another agent, or both. The agent repeats until it passes or reaches the limit of rounds, time or quota. You can stop it at any time, and you get a summary.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-meta-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-meta-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/meta-dark.webp">
  <img src="docs/img/estudio/meta-light.webp" alt="Goal met on the second of six rounds, with the criterion, the summary and the start of the diff." width="100%">
</picture>

### Review before accepting

Agents that write work in a Git copy. You read the diff, comment on lines, ask for changes in the same conversation, then commit or open a draft PR. Up to six tasks run together, so you can compare and keep the best.

<details>
<summary><b>More features</b></summary>

- **Several accounts:** work and personal, each with its own sign-in and quota. When one runs out, the app offers another and you decide.
- **Other agents:** add those that speak ACP, such as Gemini CLI, OpenCode or Goose.
- **Flows:** one agent proposes, another reviews, a third critiques. Nothing moves without your approval.
- **Offline:** with a local model, the conversation runs on your PC.
- **Automations:** a read-only request that repeats at the time you choose and only alerts you when something is new.
- **From another agent:** Claude Code and Codex, opened outside the app, can consult your team over MCP, read-only.
- **From your phone:** follow and start tasks in the browser.
- **Keyboard:** **Ctrl + K** finds tasks, conversations, projects and commands; **Ctrl + N** starts a task.
- **Seven themes** and a built-in terminal.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-fluxos-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-fluxos-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/fluxos-dark.webp">
  <img src="docs/img/estudio/fluxos-light.webp" alt="Flows with history on the left, the proposal in the center and the path of each review on the right." width="100%">
</picture>

</details>

<details>
<summary><b>What each agent does here</b></summary>

| Agent | Role |
| --- | --- |
| Claude Code and Codex | read in the conversation and write in the task copy |
| Antigravity | reads the project and plans |
| GitHub Copilot | answers the text you send, without opening the project |
| OpenCode | reads the project with a model on your PC |
| Aider | answers with a model on your PC, using the code sent along |
| ACP agents you add | write in the task copy |

</details>

## Install

1. Download the installer from [Releases](https://github.com/yStaruck/orquestra/releases/latest). It installs for your user only, no administrator needed.
2. The installer is **not digitally signed yet**, so Windows may warn you. Check the SHA-256 published with it.
3. Install and sign in to at least one agent: Claude Code, Codex or Antigravity. For local models, Ollama. Tasks that change code need Git.

## What to expect

This is a **preview**. In a trial with three tasks, Codex and Copilot split the work well, and the result passed the tests after two fixes requested by a person. The local model got its part wrong. One date bug got past every agent and only a test caught it. **Run your project's tests before accepting.**

Goals were tested with a simulated agent and real Git. Long use with real accounts is still missing.

## Security

- **The Git copy separates changes, but it is not a sandbox.** Agents and commands run with your Windows account. Use projects you trust.
- History stays on your PC, protected by Windows. External agents send data to their providers and may charge you.
- The app does not read or show your account passwords and tokens. Sign-in belongs to the official CLI.
- Phone access starts turned off, requires pairing and opens no port to the internet.
- When it opens, the app checks GitHub for the latest version, without sending your data. You can turn this off.

Found a problem? [Tell us here](https://github.com/yStaruck/orquestra/issues). The code is private, and use follows the [agreement](EULA.txt) (in Portuguese).
