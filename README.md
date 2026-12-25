<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/vitrine/m-titulo-pt-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-titulo-pt-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/vitrine/titulo-pt-dark.svg">
  <img src="docs/img/vitrine/titulo-pt-light.svg" alt="Orquestra. Vários agentes de código. Você decide o que entra." width="830">
</picture>

Claude, Codex e modelos do seu PC no mesmo projeto, com as contas que você já tem.

<a href="https://github.com/yStaruck/orquestra/releases/latest"><img src="docs/img/vitrine/baixar-pt.svg" alt="Baixar para Windows" height="58"></a>

Prévia gratuita · Windows 10 e 11 · sem cadastro · [English](README.en.md)

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-inicio.webp">
  <img src="docs/img/vitrine/inicio.webp" alt="Tela inicial do Orquestra no tema azul: projetos recentes à esquerda e três caminhos no centro, conversar sobre um projeto, nova tarefa e dividir entre agentes." width="100%">
</picture>

</div>

## Pergunte a uma equipe

Cada agente lê o projeto e responde na sua parte, lado a lado. O **Maestro** divide o pedido, e `@Nome` chama só um.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-equipe.webp">
  <img src="docs/img/vitrine/equipe.webp" alt="Conversa no tema Aurora, verde: Revisor e Segurança respondem lado a lado. À direita, a cota de cada conta, as automações e o uso do PC." width="100%">
</picture>

## Dê uma meta e um limite

Diga como conferir: um comando, outro agente ou os dois. O trabalho se repete até passar ou até o limite de rodadas, tempo ou cota.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-meta.webp">
  <img src="docs/img/vitrine/meta.webp" alt="Meta cumprida no tema Âmbar, dourado: segunda de seis rodadas, conferida por npm test e pelo Codex, com um arquivo mudado." width="100%">
</picture>

## Revise antes de aceitar

As mudanças ficam em uma cópia Git. Comente na linha, peça o ajuste e só então grave o commit ou abra o PR.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-revisao.webp">
  <img src="docs/img/vitrine/revisao.webp" alt="Revisão no tema Nebulosa, ameixa: diff com um comentário na linha nova e os botões Gravar commit e Enviar e abrir PR." width="100%">
</picture>

## Um propõe, outro revisa, o terceiro critica

Nos **Fluxos**, cada etapa mostra o que fez e quanto usou. Nada segue sem o seu aceite.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-fluxos.webp">
  <img src="docs/img/vitrine/fluxos.webp" alt="Fluxos no tema claro Marfim: histórico à esquerda, a proposta no centro e as rodadas de cada papel à direita." width="100%">
</picture>

## Trabalho e pessoal, sem misturar

Cada conta tem login e cota próprios. Quando uma acaba, o app oferece outra, e quem escolhe é você.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-contas.webp">
  <img src="docs/img/vitrine/contas.webp" alt="Contas de Claude e Codex nas preferências, no tema azul com destaque coral: uma em uso e outra pronta para usar em cada provedor." width="100%">
</picture>

## Com a sua cor

São sete temas e quatro cores de destaque. Aqui, a mesma tela em Orquestra, Aurora, Âmbar, Nebulosa e Marfim.

<picture>
  <source media="(max-width: 600px)" srcset="docs/img/vitrine/m-temas.webp">
  <img src="docs/img/vitrine/temas.webp" alt="A mesma conversa cortada em cinco faixas diagonais, uma por tema: azul, verde, dourado, ameixa e claro." width="100%">
</picture>

<details>
<summary><b>Também no app</b></summary>

- **Conversa contínua:** no pedido seguinte, Claude e Codex lembram do que já foi dito na tarefa.
- **Várias tarefas:** até seis ao mesmo tempo, para comparar e ficar com a melhor.
- **Outros agentes:** adicione os que falam ACP, como Gemini CLI, OpenCode ou Goose.
- **Sem internet:** converse com um modelo que roda no seu PC.
- **Automações:** um pedido de leitura que se repete no horário escolhido.
- **Do celular:** acompanhe e comece tarefas pelo navegador. Vem desligado e exige pareamento.
- **Por MCP:** Claude Code e Codex, abertos fora do app, consultam a sua equipe, só para leitura.
- **Teclado:** **Ctrl + K** busca em tudo, **Ctrl + N** começa uma tarefa. Há um terminal próprio.

| Agente | O que faz aqui |
| --- | --- |
| Claude Code e Codex | leem na conversa e escrevem na cópia da tarefa |
| Agentes ACP | escrevem na cópia da tarefa |
| Antigravity | lê o projeto e planeja |
| OpenCode | lê o projeto com um modelo do seu PC |
| GitHub Copilot e Aider | respondem ao texto ou código que você envia |

</details>

## Instale

1. **Baixe** o instalador em [Releases](https://github.com/yStaruck/orquestra/releases/latest). Ele não pede administrador.
2. **Confira** o SHA-256 publicado com ele e abra. O instalador ainda não tem assinatura digital, então o Windows pode avisar.
3. **Conecte** um agente: Claude Code, Codex, Antigravity ou um modelo local pelo Ollama. Para mudar código, instale também o Git.

## Antes de usar

- **É uma prévia.** Tarefas e metas foram testadas com Claude e Codex reais em projetos pequenos. Agentes ACP, só com um agente simulado, e várias contas, sem uma segunda conta real. Rode os testes do seu projeto antes de aceitar.
- **A cópia Git não é uma sandbox.** Os agentes rodam com a sua conta do Windows. Use em projetos de confiança.
- **Agentes externos enviam dados** aos provedores deles e podem cobrar. O histórico do app fica no seu PC. Para continuar a conversa, o Claude e o Codex também gravam a sessão nele; dá para desligar em **Preferências → Agentes**.
- **O app não lê nem mostra suas senhas.** O login é na ferramenta oficial de cada agente. Não há telemetria: ao abrir, ele só consulta no GitHub se há versão nova.

<div align="center">

[Relatar um problema](https://github.com/yStaruck/orquestra/issues) · [Versões](https://github.com/yStaruck/orquestra/releases) · [Contrato de uso](EULA.txt)

</div>
