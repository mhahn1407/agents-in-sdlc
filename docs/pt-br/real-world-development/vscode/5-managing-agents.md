---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o Copilot trabalha de forma autônoma: explora o código, sugere alterações, edita arquivos e executa comandos. Como esse trabalho ocorre na máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e cada alteração de arquivo. Você pode revisar cada diff, aceitar ou rejeitar alterações individuais e orientar a conversa com novos prompts.

Nesta lição, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real;
- revisar e aceitar as alterações propostas;
- orientar o agente no meio da sessão para adicionar um modo claro junto ao modo de alto contraste.

## Cenário

O agente de acessibilidade está implementando o modo de alto contraste. A equipe pediu também um modo claro para pessoas que consideram o tema padrão muito escuro. Em vez de iniciar uma conversa nova, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

1. Retorne à visualização do Copilot Chat.
2. Observe as leituras de arquivo, as alterações propostas e os comandos que o agente solicita.
3. Revise cada diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para desfazer e solicitar outra tentativa.
4. Abra o indicador **Files changed** para ver o conjunto completo de arquivos modificado nesta sessão.

> [!NOTE]
> Se uma chamada de ferramenta pedir autorização, como executar um comando no terminal, o agente pausará e mostrará um aviso **Allow**. Aprove somente os comandos com os quais você se sentir confortável.

## Orientar o agente para adicionar modo claro

1. No campo de entrada do Copilot Chat, envie:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente continuará no contexto da conversa, revisará as alterações já feitas e proporá alterações para o modo claro.
3. Revise cada novo diff com **Keep** ou **Undo**.
4. Use o botão **Stop** se o agente seguir uma direção indesejada e envie uma instrução de correção.

## Revisar o conjunto de alterações

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados.
3. Confira atributos ARIA, navegação pelo teclado, HTML semântico e persistência em `localStorage`.
4. Quando estiver satisfeito, confirme e publique as alterações na próxima lição.

## Resumo

Você monitorou e orientou uma sessão em andamento, revisou cada alteração e enviou prompts de acompanhamento sem perder o contexto.

Nesta lição, você explorou:

- monitoramento do trabalho de um agente em tempo real;
- aceitação e rejeição de alterações individuais;
- orientação de uma sessão com prompts de acompanhamento.

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
