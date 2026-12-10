---
title: "Exercício 3 - Testar a funcionalidade com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: modo de agente][previous-lesson] · [Próxima lição: agentes personalizados →][next-lesson]

Você criou a funcionalidade de filtragem no modo de agente. Antes de abrir um pull request, confirme que ela funciona no navegador. Em vez de clicar pela aplicação manualmente, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot controle um navegador real.

Nesta lição, você vai:

- aprender o que é o Model Context Protocol (MCP);
- adicionar o servidor MCP do Playwright ao workspace;
- pedir ao Copilot que teste a filtragem em um navegador;
- publicar a branch e abrir um pull request.

## O que é Model Context Protocol (MCP)?

O [MCP](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que agentes de IA comuniquem-se com ferramentas e serviços externos em tempo real.

Servidores MCP atuam como ponte entre o agente e ferramentas externas. Cada servidor representa um conjunto diferente de ferramentas e recursos.

## Revise a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores disponíveis no workspace.

1. Abra `.vscode/mcp.json`.
2. Observe o servidor `github` já configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

## Adicione o Playwright MCP

Adicione uma entrada `playwright` ao lado de `github`:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Ao contrário do servidor remoto `github`, o servidor `playwright` é local e usa `npx @playwright/mcp@latest`.

## Inicie e confie no servidor

O VS Code inicia servidores MCP sob demanda.

1. Selecione **Start** acima da entrada `playwright`.
2. Quando solicitado, revise a configuração e confirme que confia no servidor.

> [!NOTE]
> Se o navegador ainda não estiver instalado, peça ao Copilot para executar `npx playwright install chromium`.

## Teste a filtragem

Com o aplicativo em execução em `http://localhost:4321`, envie:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates.
3. Clear it, then apply a publisher filter.
4. Combine both filters and confirm the results respect both.

Report what you observe at each step.
```

Revise o relatório e compare-o com os critérios da issue.

## Publique e crie o pull request

1. Revise as alterações no painel **Source Control**.
2. Confirme e publique a branch `filtering-vscode`.
3. Inicie uma nova conversa no Copilot Chat.
4. Peça ao Copilot que encontre a issue e crie o PR.
5. Não mescle o PR nesta lição.

> [!CAUTION]
> Trate servidores MCP como outras dependências. Revise o código-fonte, confirme o editor e considere as implicações de segurança antes de conceder acesso a recursos sensíveis.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp-server]: https://github.com/github/github-mcp-server
