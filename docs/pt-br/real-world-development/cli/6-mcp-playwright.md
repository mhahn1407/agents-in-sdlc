---
title: "Lição 6 - Validar a funcionalidade com o Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar a funcionalidade de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como já destacamos, escrever código envolve mais do que apenas escrever código. Precisamos trabalhar com dados, serviços externos e permitir outras automações para o Copilot. É nesse contexto que os servidores MCP entram em ação. Eles permitem que o Copilot vá além do que já está integrado à CLI e tenha acesso a ainda mais ferramentas e serviços.

Nesta lição, você vai:

- entender o que é o Model Context Protocol (MCP) e como o Copilot CLI o usa;
- adicionar o servidor MCP do Playwright, caso ainda não esteja disponível;
- pedir ao agente que controle um navegador e explore a funcionalidade de filtragem.

## Cenário

Embora testes unitários e de ponta a ponta sejam importantes, validar alterações na interface exige interação real com ela. Você quer permitir que o Copilot use o site em que está trabalhando como faria uma pessoa usuária, tornando a avaliação das alterações mais automatizada e aumentando a confiança de que elas funcionam como esperado.

## O que é o Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] oferece aos agentes de IA uma forma de se comunicar com ferramentas e serviços externos. Ao usar o MCP, agentes de IA podem se comunicar em tempo real com ferramentas e serviços externos. Isso permite acessar informações atualizadas e executar ações em seu nome.

Essas ferramentas e recursos são disponibilizados por meio de um servidor MCP, que atua como ponte entre o agente de IA e as ferramentas ou serviços externos. Cada servidor MCP representa um conjunto diferente de ferramentas e recursos que o agente pode acessar.

Alguns servidores MCP populares são:

- **[Servidor MCP do GitHub][github-mcp]**: fornece acesso a APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Servidor MCP do Playwright][playwright-mcp-server]**: fornece capacidades de automação de navegador usando Playwright.

Há muitos outros servidores MCP disponíveis. O GitHub mantém um [registro MCP][mcp-registry] para facilitar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Trate os servidores MCP como trataria qualquer outra dependência do projeto. Antes de usar um, revise o código-fonte, confirme o editor e considere as implicações de segurança.

## Adicione o servidor MCP do Playwright

Se o servidor MCP do Playwright ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site como uma pessoa usuária.

> [!NOTE]
> Se o Playwright MCP já estiver configurado no Copilot CLI, pule estas etapas e continue na próxima seção.

1. Retorne ao Codespace.
2. Abra o diálogo para adicionar um servidor MCP digitando o seguinte comando no Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. Em name, digite `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** pressionando <kbd>Enter</kbd> e depois <kbd>Tab</kbd>.
5. Cole o seguinte no diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar o servidor MCP.
7. Pressione <kbd>Esc</kbd> para sair do diálogo MCP.

## Peça ao Copilot que explore a funcionalidade pelo Playwright

Antes, você confirmou manualmente que a funcionalidade se comportava como esperado. Agora vamos usar o servidor MCP do Playwright disponível no Copilot para fazer a mesma verificação.

1. Use o seguinte prompt para pedir ao Copilot que use o servidor MCP do Playwright e valide a funcionalidade:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Você não precisa explicar ao Copilot que deve usar o servidor MCP, porque ele normalmente descobre isso sozinho. Ainda assim, como você sabe qual ferramenta deve ser usada, vale a pena apontar a direção no prompt. Isso ajuda a obter resultados mais consistentes e economiza alguns tokens.

2. Observe o Copilot listar as etapas executadas no navegador para confirmar o funcionamento da funcionalidade.
3. Leia o relatório e confirme que tudo se comporta como esperado.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, encerrará o servidor e fornecerá um relatório.

## Resumo e próximos passos

Parabéns! Você usou o servidor MCP do Playwright para explorar a funcionalidade em um navegador real pelo Copilot CLI. Em resumo, você:

- aprendeu o que é o Model Context Protocol (MCP) e como o Copilot CLI o usa;
- adicionou o servidor MCP do Playwright, caso não estivesse disponível;
- pediu ao agente que controlasse um navegador e explorasse a funcionalidade de filtragem.

Em seguida, você [criará um agente personalizado de QA][next-lesson], reunindo a skill e as ferramentas do navegador em uma função especializada.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
