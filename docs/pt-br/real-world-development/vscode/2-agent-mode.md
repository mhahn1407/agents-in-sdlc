---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo uma atualização simples em um aplicativo pode exigir alterações em vários arquivos e operações como executar testes. O modo de agente do Copilot foi criado para atuar de forma autônoma no IDE: explora a estrutura do projeto, realiza alterações, executa tarefas como testes e corrige erros descobertos.

> [!NOTE]
> Apesar dos nomes semelhantes, o modo de agente e o agente de nuvem atendem a experiências diferentes. O modo de agente executa as tarefas no IDE e permite ciclos rápidos de feedback. O agente de nuvem atua de forma assíncrona, como uma pessoa colega da equipe.

Neste exercício, você aprenderá como:

- o modo de agente explora o projeto, identifica arquivos relevantes e coordena alterações;
- o modo de agente implementa novas funcionalidades na interface e na camada de dados;
- revisar alterações e testes antes de mesclá-los ao código.

## Cenário

Você permitirá que as pessoas filtrem jogos por categoria e editora. A base de dados já possui um helper de editoras criado na lição anterior.

## Execute o site da Tailspin Toys

1. Retorne ao codespace e confirme que está em `main`.
2. Abra um novo terminal e crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicie o site:

   ```bash
   npm run dev
   ```

4. Quando o servidor estiver pronto, abra `http://localhost:4321`.

> [!NOTE]
> Em um codespace, selecionar o endereço local no terminal pode abrir uma URL privada vinculada ao codespace.

## Explore o backlog

No Copilot Chat, selecione **Agent** e envie:

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

Revise a lista priorizada pelo Copilot.

## Revise os arquivos de instruções

Antes de pedir ao agente que gere código, revise `.github/instructions/ui.instructions.md`. Observe orientações sobre arquitetura, componentes, testabilidade e acessibilidade.

## Implemente a filtragem

1. Continue na conversa ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.
3. Confirme que **Agent** está selecionado.
4. Escolha o modelo informado pelo workshop, se necessário.
5. Envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

Observe o agente explorar os arquivos, alterar a camada de dados e a interface e executar os testes. Revise o diff e corrija eventuais falhas.

Depois de confirmar o funcionamento no navegador e revisar o código, selecione **Keep** no Copilot Chat.

## Exercício bônus - implementar paginação

À medida que a lista de jogos cresce, será necessário ativar a paginação. Use o que aprendeu nesta lição e peça ao Copilot para atualizar o site com paginação. Considere:

- seguir as melhores práticas existentes e usar os arquivos de instruções;
- decidir como implementar a paginação e se a pessoa usuária poderá selecionar o tamanho da página;
- fornecer ao Copilot orientações claras no prompt;
- iterar com o GitHub Copilot e adicionar contexto quando necessário.

## Recursos

- [Modos Copilot: perguntar, editar e agente][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

## Resumo

Você usou o modo de agente para implementar funcionalidades coordenadas na interface, na camada de dados e nos testes.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
