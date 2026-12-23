<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/partitura-pt-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/partitura-pt-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/partitura-pt-dark.svg">
  <img src="docs/img/topo/partitura-pt-light.svg" alt="Orquestra. Uma pauta com cinco linhas, uma por branch. As notas passam por proposta, revisão e crítica e chegam à sua decisão. O que falha volta." width="100%">
</picture>

**Um aplicativo para Windows que coloca vários agentes de código para trabalhar no mesmo projeto.**

Cada tarefa roda em uma cópia Git separada. Você compara o que cada agente fez e decide o que entra.

[Escolha um caminho](#escolha-um-caminho) · [O que esperar](#o-que-esperar-hoje) · [Segurança](#segurança) · [English](README.en.md)

</div>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/img/estudio/inicio-dark.webp">
  <img src="docs/img/estudio/passeio.webp" alt="Passeio pelo Orquestra: início, chat, fluxos e preferências, cada tela em um tema diferente. Dados de exemplo." width="100%">
</picture>

## Escolha um caminho

Toque em um deles para ver a tela.

<details>
<summary><b>Conversar sobre um projeto</b></summary>

Abra uma pasta e pergunte. Com um modelo local, funciona sem internet. Fixe uma decisão, busque nas conversas com **Ctrl + K** ou leve a pergunta para Fluxos.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-chat-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-chat-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/chat-dark.webp">
  <img src="docs/img/estudio/chat-light.webp" alt="Chat com busca nas conversas, código com botão de copiar e ações em cada resposta." width="100%">
</picture>

</details>

<details>
<summary><b>Lapidar uma ideia em Fluxos</b></summary>

Um agente propõe, outro revisa, um terceiro critica. O que falha volta, dentro do limite de rodadas que você define. Nada anda sem o seu aceite.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-fluxos-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-fluxos-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/fluxos-dark.webp">
  <img src="docs/img/estudio/fluxos-light.webp" alt="Fluxos com o histórico à esquerda, a proposta no centro e o caminho de cada revisão à direita." width="100%">
</picture>

</details>

<details>
<summary><b>Dividir entre agentes</b></summary>

Até seis tarefas ao mesmo tempo, cada uma em sua cópia Git. Você compara os resultados e decide o que integrar.

| Agente | O que faz aqui |
| --- | --- |
| Codex | escreve na cópia da tarefa |
| Claude Code | lê o projeto e analisa |
| GitHub Copilot | responde ao texto que você envia, sem abrir o projeto |
| Antigravity | lê o projeto e planeja |
| Aider e OpenCode | sugerem código com modelos locais do Ollama, sem alterar arquivos |

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/estudio/m-inicio-dark.webp">
  <source media="(max-width: 600px)" srcset="docs/img/estudio/m-inicio-light.webp">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/inicio-dark.webp">
  <img src="docs/img/estudio/inicio-light.webp" alt="Início com três caminhos: conversar sobre um projeto, nova tarefa e dividir entre agentes." width="100%">
</picture>

</details>

<details>
<summary><b>Deixar com a sua cara</b></summary>

Sete temas, cor de destaque, terminal próprio e tamanho do texto com **Ctrl +** e **Ctrl −**. Não achou um ajuste? Use a busca em **Preferências** (**Ctrl + ,**).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/estudio/preferencias-dark.webp">
  <img src="docs/img/estudio/preferencias-light.webp" alt="Preferências com busca de ajustes e sete temas." width="100%">
</picture>

</details>

## O que esperar hoje

Ensaiamos três tarefas em um projeto de teste: corrigir um defeito, criar uma função em três arquivos com três agentes e revisar código com erro.

- Codex e Copilot dividiram o trabalho bem. O resultado integrado passou em todos os testes, depois de duas correções pedidas por uma pessoa.
- O modelo local explica código e ajuda em tarefas simples, mas errou a parte que recebeu e não serviu como revisor.
- Um erro de data passou pelos agentes e só apareceu em um teste. **Rode os testes do projeto antes de aceitar.**

## Economia de tokens

O app monta no seu PC um mapa do código e o envia com o pedido, para o agente procurar menos. Em 6 perguntas de leitura feitas duas vezes ao Claude Haiku, os tokens de entrada caíram 65% e o custo, 30%, com as mesmas 12 respostas certas. O seu projeto pode dar outro resultado.

## Segurança

- O histórico fica no seu PC, protegido pelo Windows. Conversas privadas somem ao fechar.
- Agentes externos enviam dados aos provedores deles e podem cobrar.
- Uma cópia Git separa as mudanças, mas **não é uma sandbox**: os agentes rodam com a sua conta. Use projetos e programas em que você confia.

## Disponibilidade

Prévia em desenvolvimento, sem download público. Esta página mostra o projeto; o código é privado.
