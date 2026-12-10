---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nas lições anteriores, você pediu ao agente de nuvem que assumisse tarefas voltadas à experiência de usuário e às funcionalidades. Embora o agente opere de forma assíncrona e autônoma, monitorar essas tarefas continua importante.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas;
- orientar uma sessão em andamento e solicitar funcionalidades adicionais.

## Cenário

Depois de atribuir ao agente a criação do modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o agente já estava alterando os estilos e adicionando controles, essa funcionalidade parecia uma extensão natural.

## Revise as tarefas

1. Navegue até a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe as tarefas no painel principal e no painel lateral. Você verá o trabalho atribuído ao Copilot.
3. Selecione uma tarefa em execução e revise as operações realizadas.
4. Observe o painel do pull request à direita para monitorar arquivos alterados e resultados.

## Oriente o agente

Solicite ao agente que adicione o modo claro enquanto mantém o modo de alto contraste:

```plaintext
While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
```

Envie o prompt pelo diálogo **Steer active session while Copilot is working**. O Copilot incorporará a solicitação ao fluxo.

## Resumo

Você monitorou tarefas pelo mission control e redirecionou uma sessão em andamento para ampliar o escopo.
