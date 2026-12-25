<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/vitrine/m-titulo-en-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-titulo-en-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/vitrine/titulo-en-dark.svg">
  <img src="docs/img/vitrine/titulo-en-light.svg" alt="Orquestra. Many coding agents. You decide what gets in." width="830">
</picture>

Claude, Codex and models on your own PC in one project, using the accounts you already have.

<a href="https://github.com/yStaruck/orquestra/releases/latest"><img src="docs/img/vitrine/baixar-en.svg" alt="Download for Windows" height="58"></a>

Free preview · Windows 10 and 11 · interface in Portuguese · [Português](README.md)

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-inicio.webp">
  <img src="docs/img/vitrine/inicio.webp" alt="Orquestra home screen in the blue theme: recent projects on the left and three paths in the center, talk about a project, new task and split between agents." width="100%">
</picture>

</div>

## Ask a team

Each agent reads the project and answers its own part, side by side. The **Maestro** splits the request, and `@Name` calls just one.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-equipe.webp">
  <img src="docs/img/vitrine/equipe.webp" alt="Conversation in the green Aurora theme: Reviewer and Security answer side by side. On the right, the quota of each account, automations and PC usage." width="100%">
</picture>

## Set a goal and a limit

Say how to check it: a command, another agent or both. The work repeats until it passes or reaches the limit of rounds, time or quota.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-meta.webp">
  <img src="docs/img/vitrine/meta.webp" alt="Goal met in the golden Âmbar theme: second of six rounds, checked by npm test and Codex, with one changed file." width="100%">
</picture>

## Review before you accept

Changes stay in a Git copy. Comment on a line, ask for a fix, and only then commit or open the PR.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-revisao.webp">
  <img src="docs/img/vitrine/revisao.webp" alt="Review in the plum Nebulosa theme: a diff with a comment on the new line and buttons to commit or open a PR." width="100%">
</picture>

## One proposes, one reviews, one critiques

In **Flows**, each step shows what it did and how much it used. Nothing moves on without your approval.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-fluxos.webp">
  <img src="docs/img/vitrine/fluxos.webp" alt="Flows in the light Marfim theme: history on the left, the proposal in the center and the rounds of each role on the right." width="100%">
</picture>

## Work and personal, kept apart

Each account has its own login and quota. When one runs out, the app offers another, and you choose.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-contas.webp">
  <img src="docs/img/vitrine/contas.webp" alt="Claude and Codex accounts in the preferences, in the blue theme with a coral accent: one in use and another ready for each provider." width="100%">
</picture>

## In your color

There are seven themes and four accent colors. Here is the same screen in Orquestra, Aurora, Âmbar, Nebulosa and Marfim.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-temas.webp">
  <img src="docs/img/vitrine/temas.webp" alt="The same conversation cut into five diagonal strips, one per theme: blue, green, gold, plum and light." width="100%">
</picture>

<details>
<summary><b>Also in the app</b></summary>

- **Continuous conversation:** on the next request, Claude and Codex remember what was said in the task.
- **Several tasks:** up to six at once, to compare and keep the best.
- **Other agents:** add the ones that speak ACP, such as Gemini CLI, OpenCode or Goose.
- **Offline:** talk to a model that runs on your PC.
- **Automations:** a read-only request that repeats at the time you choose.
- **From your phone:** follow and start tasks in the browser. It is off by default and requires pairing.
- **Over MCP:** Claude Code and Codex, opened outside the app, can consult your team, read-only.
- **Keyboard:** **Ctrl + K** searches everything, **Ctrl + N** starts a task. There is a built-in terminal.

| Agent | What it does here |
| --- | --- |
| Claude Code and Codex | read in the conversation and write in the task copy |
| ACP agents | write in the task copy |
| Antigravity | reads the project and plans |
| OpenCode | reads the project with a model on your PC |
| GitHub Copilot and Aider | answer the text or code you send |

</details>

## Install

1. **Download** the installer from [Releases](https://github.com/yStaruck/orquestra/releases/latest). It does not ask for administrator rights.
2. **Check** the SHA-256 published with it, then open it. The installer is not digitally signed yet, so Windows may warn you.
3. **Connect** an agent: Claude Code, Codex, Antigravity or a local model through Ollama. To change code, install Git too.

## Before you use it

- **This is a preview.** Tasks and goals were tested with real Claude and Codex accounts on small projects. ACP agents only with a simulated one, and several accounts without a second real one. Run your project's tests before you accept.
- **A Git copy is not a sandbox.** Agents run with your Windows account. Use it on projects you trust.
- **External agents send data** to their providers and may charge you. The app history stays on your PC. To continue a conversation, Claude and Codex also save the session there; turn it off under **Preferências → Agentes**.
- **The app does not read or show your passwords.** You sign in with each agent's official tool. There is no telemetry: on start, it only checks GitHub for a new version.

<div align="center">

[Report a problem](https://github.com/yStaruck/orquestra/issues) · [Releases](https://github.com/yStaruck/orquestra/releases) · [Terms of use](EULA.txt)

</div>
