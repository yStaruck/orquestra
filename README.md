<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/partitura-pt-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/partitura-pt-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/partitura-pt-dark.svg">
  <img src="docs/img/topo/partitura-pt-light.svg" alt="Orquestra. Uma pauta com cinco linhas, uma por branch. As notas passam por proposta, revisão e crítica e chegam à sua decisão. O que falha volta." width="100%">
</picture>

**Vários agentes de código no mesmo projeto. Você decide o que entra.**

Aplicativo para Windows. Usa as contas que você já tem.

### [Baixar para Windows](https://github.com/yStaruck/orquestra/releases/latest)

<sub>Prévia gratuita · Windows 10 e 11 · sem conta no Orquestra e sem telemetria</sub>

[O que dá para fazer](#o-que-dá-para-fazer) · [Instalar](#instalar) · [O que esperar](#o-que-esperar) · [Segurança](#segurança) · [English](README.en.md)

</div>

## O que dá para fazer

### Perguntar a uma equipe

Claude, Codex, Antigravity e um modelo do seu PC leem o projeto e respondem lado a lado, sem mudar nada. O **Maestro** divide o pedido, **@Nome** chama só um, e as respostas podem se conferir ou virar uma só.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-equipe-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-equipe-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/equipe-dark.webp">
  <img src="docs/img/estudio/equipe-light.webp" alt="Equipe respondendo a um pedido: Revisor, Segurança e Testes, cada um com a própria parte. À direita, cotas das contas, metas e uso do PC." width="100%">
</picture>

### Dar uma meta e um limite

Diga o que precisa ficar pronto e como conferir: um comando, como `npm test`, outro agente, ou os dois. O agente repete até passar ou até o limite de rodadas, tempo ou cota. Você para quando quiser e recebe um resumo.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-meta-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-meta-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/meta-dark.webp">
  <img src="docs/img/estudio/meta-light.webp" alt="Meta cumprida na segunda de seis rodadas, com o critério, o resumo e o começo do diff." width="100%">
</picture>

### Revisar antes de aceitar

Quem escreve trabalha em uma cópia Git. Você lê o diff, comenta nas linhas, pede ajustes na mesma conversa e grava o commit ou abre um PR em rascunho. Até seis tarefas rodam juntas, para comparar e ficar com a melhor.

<details>
<summary><b>Mais recursos</b></summary>

- **Várias contas:** trabalho e pessoal, com login e cota próprios. Quando uma acaba, o app oferece outra e você decide.
- **Outros agentes:** adicione os que falam ACP, como Gemini CLI, OpenCode ou Goose.
- **Fluxos:** um agente propõe, outro revisa, um terceiro critica. Nada anda sem o seu aceite.
- **Sem internet:** com um modelo local, a conversa roda no seu PC.
- **Automações:** um pedido de leitura que se repete no horário escolhido e só avisa quando há novidade.
- **De outro agente:** Claude Code e Codex, abertos fora do app, consultam a sua equipe por MCP, só para leitura.
- **Do celular:** acompanhe e comece tarefas pelo navegador.
- **Teclado:** **Ctrl + K** acha tarefas, conversas, projetos e comandos; **Ctrl + N** começa uma tarefa.
- **Sete temas** e terminal próprio.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-fluxos-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-fluxos-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/fluxos-dark.webp">
  <img src="docs/img/estudio/fluxos-light.webp" alt="Fluxos com o histórico à esquerda, a proposta no centro e o caminho de cada revisão à direita." width="100%">
</picture>

</details>

<details>
<summary><b>O que cada agente faz aqui</b></summary>

| Agente | Papel |
| --- | --- |
| Claude Code e Codex | leem na conversa e escrevem na cópia da tarefa |
| Antigravity | lê o projeto e planeja |
| GitHub Copilot | responde ao texto que você envia, sem abrir o projeto |
| OpenCode | lê o projeto com um modelo do seu PC |
| Aider | responde com um modelo do seu PC ao código enviado junto |
| Agentes ACP que você adicionar | escrevem na cópia da tarefa |

</details>

## Instalar

1. Baixe o instalador em [Releases](https://github.com/yStaruck/orquestra/releases/latest). Ele instala só para você, sem pedir administrador.
2. O instalador **ainda não tem assinatura digital**, então o Windows pode avisar. Confira o SHA-256 publicado com ele.
3. Instale e conecte ao menos um agente: Claude Code, Codex ou Antigravity. Para modelos locais, o Ollama. As tarefas que mudam código precisam do Git.

## O que esperar

É uma **prévia**. Em um ensaio com três tarefas, Codex e Copilot dividiram bem o trabalho e o resultado passou nos testes depois de duas correções pedidas por uma pessoa. O modelo local errou a parte dele. Um erro de data passou por todos os agentes e só apareceu em um teste. **Rode os testes do projeto antes de aceitar.**

As metas foram testadas com um agente simulado e Git de verdade. Falta uso longo com contas reais.

## Segurança

- **A cópia Git separa mudanças, mas não é uma sandbox.** Agentes e comandos rodam com a sua conta do Windows. Use em projetos de confiança.
- O histórico fica no seu PC, protegido pelo Windows. Agentes externos enviam dados aos provedores deles e podem cobrar.
- O app não lê nem mostra as senhas e os tokens das suas contas. O login é da CLI oficial.
- O acesso pelo celular começa desligado, exige pareamento e não abre porta para a internet.
- Ao abrir, o app consulta a versão mais nova no GitHub, sem enviar dados seus. Dá para desligar.

Encontrou um problema? [Conte aqui](https://github.com/yStaruck/orquestra/issues). O código é privado, e o uso segue o [contrato](EULA.txt).
