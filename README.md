<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/header-pt-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/header-pt-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/header-pt-dark.svg">
  <img src="docs/img/topo/header-pt-light.svg" alt="Orquestra, estúdio de agentes de código para Windows. Prévia 0.3.0-alpha.5." width="100%">
</picture>

<sub>**Português** · [English](README.en.md)</sub>

**Um estúdio para Windows onde conversas, terminal, agentes e árvores Git ficam no mesmo projeto.**

<sub>[O que dá para fazer](#o-que-dá-para-fazer) · [Economia de tokens](#economia-de-tokens) · [Segurança](#segurança-e-privacidade)</sub>

</div>

## O que é

Você abre uma pasta e trabalha com modelos locais ou com as CLIs de agentes que já instalou. Cada tarefa que altera código roda em uma área de trabalho Git própria. Você compara os resultados e decide o que integrar. Nada é integrado sozinho.

É uma prévia. Há limites e validações em aberto.

![Tela inicial do Orquestra com projetos à esquerda, ações Git e agentes detectados, em um cenário de teste](docs/img/inicio.png)

<sub>As capturas usam dados de demonstração. A disponibilidade de cada modelo depende da sua instalação.</sub>

## O que dá para fazer

| Ponto de partida | Caminho |
| --- | --- |
| Uma pasta, com ou sem Git | **Abrir pasta** → **Chat** |
| Um repositório no GitHub | **GitHub** → entrar, escolher repositório e destino → **Clonar e abrir** |
| Uma ideia | **Novo projeto** cria uma pasta com README. Em **Fluxos**, descreva o resultado |
| Uma CLI já instalada | Abra o **Terminal** do projeto. **Ctrl + J** volta ao chat |
| Tarefas em paralelo | **Coordenar lote**, com até seis tarefas, em um repositório com commit inicial |

Agentes reconhecidos: Claude Code (leitura), Codex (pode escrever na árvore da tarefa), GitHub Copilot (conversa), Antigravity (planejamento), Aider e OpenCode (com Ollama local). O chat usa llama.cpp, Ollama ou LM Studio.

### Fluxos: uma proposta, duas leituras e a sua decisão

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/img/topo/m/fluxo-pt-dark.svg">
  <source media="(max-width: 600px)" srcset="docs/img/topo/m/fluxo-pt-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/topo/fluxo-pt-dark.svg">
  <img src="docs/img/topo/fluxo-pt-light.svg" alt="Fluxo em quatro passos: proposta do implementador, revisão dos critérios, crítica da proposta e do parecer, e a sua decisão." width="100%">
</picture>

Uma falha pode devolver o trabalho ao implementador, dentro do limite de rodadas que você definir. O fluxo trabalha com texto. O seu aceite libera a preparação de um lote Git, com revisão das instruções antes de iniciar as CLIs.

<details>
<summary><b>Ver o editor de fluxos</b></summary>

![Editor de fluxos com modelos locais, sugestões e ciclo de revisão](docs/img/fluxos.png)

</details>

### Contexto que você pode conferir

- **Fixar** mantém uma decisão no contexto.
- **Ver contexto** mostra a mensagem antes do envio.
- **Memória** é opcional e recupera até dois trechos relacionados do mesmo projeto. Conversas privadas ficam de fora.

<details>
<summary><b>Ver o chat</b></summary>

![Chat com histórico, sugestões, controles de memória e atividade](docs/img/chat.png)

</details>

### Do seu jeito

Em **Preferências → Aparência** (**Ctrl + ,**) há sete temas: Orquestra, Grafite, Aurora, Âmbar, Nebulosa, Marfim e Alto contraste. O terminal pode acompanhar o tema ou ter uma paleta própria.

<details>
<summary><b>Ver os temas</b></summary>

![Preferências de aparência com sete temas, destaque e densidade](docs/img/temas.png)

</details>

## Economia de tokens

O Orquestra monta no seu PC um mapa do código e o envia junto do pedido. O agente sabe onde procurar e dá menos voltas de busca. O mapa não usa modelo e tem até 1.900 tokens. Linhas que parecem credencial ficam de fora. Vale para Claude, Codex e Antigravity. O Copilot não recebe o mapa.

| Claude Haiku, 22/12/2026 | Antes | Com o mapa | Diferença |
| --- | ---: | ---: | ---: |
| Tokens de entrada | 619.664 | 218.468 | -65% |
| Voltas | 69 | 37 | -46% |
| Custo informado pela CLI | US$ 0,0314 | US$ 0,0219 | -30% |
| Tempo mediano | 11,0 s | 7,2 s | -35% |
| Respostas certas | 12 de 12 | 12 de 12 | igual |

**Limites da medição:** 6 perguntas, 2 vezes cada, só leitura de código. No Codex, em 3 perguntas, a entrada caiu 61%, mas só 9% fora do cache. O Antigravity ainda não foi medido. Não tome esses números como garantia para o seu projeto.

## Segurança e privacidade

- O histórico fica no seu PC, em SQLite, com o conteúdo protegido por DPAPI. Conversas privadas ficam só na memória até fechar o aplicativo.
- Agentes externos enviam dados aos seus provedores e seguem políticas e custos próprios.
- Uma árvore Git separa as alterações, mas **não é uma sandbox**. Os agentes rodam com os privilégios da sua conta e podem ler logins salvos no perfil. Use repositórios e executáveis de confiança.
- Os filtros de credenciais são heurísticos. Não cole segredos nas mensagens.

## Disponibilidade

Prévia em desenvolvimento, sem download público. Esta página mostra o projeto; o código é privado.
