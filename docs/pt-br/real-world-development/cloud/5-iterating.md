---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse uma seção de jogos relacionados e implementasse recursos de acessibilidade. Agora vamos explorar as alterações geradas e, quando necessário, fornecer feedback ao Copilot para melhorar seu trabalho.

### Cenário

Como já destacamos várias vezes, os fundamentos do design de software e do DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir o processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de encaminhar o trabalho ao restante da equipe.

## Segurança e o agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- o Copilot tem acesso de leitura ao repositório e acesso de escrita somente à branch que ele usa para o código;
- o agente de nuvem é executado no GitHub Actions em um ambiente temporário e separado;
- workflows do GitHub Actions exigem aprovação humana;
- o acesso a recursos externos é limitado por padrão, inclusive servidores MCP.

## Revise a documentação gerada

Comece pelo primeiro pull request (PR) criado pelo agente de nuvem — a adição de documentação ao código.

1. Retorne ao repositório no GitHub.
2. Selecione **Pull Requests**.
3. Abra o PR cujo título seja semelhante a **Add missing documentation**.
4. Revise as alterações na guia **Files changed**.
5. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário.
6. Quando tudo estiver correto, retorne à guia **Conversation**.
7. Aprove os workflows caso apareça um indicador de workflows aguardando execução.
8. Confirme que as verificações do projeto do aplicativo Astro passam.

## Solicite alterações ao GitHub Copilot

Você pode pedir alterações ao Copilot em comentários no PR ou em linhas específicas do código. Marque `@copilot` como faria com outro integrante da equipe.

- adicione cabeçalhos de comentário no início de cada arquivo de código;
- adicione comentários TSDoc a arquivos TypeScript e Astro;
- crie um README que descreva a estrutura da aplicação Astro.

1. Adicione um comentário solicitando uma alteração e marque `@copilot`.
2. Selecione **View Session** para acompanhar o trabalho.
3. Volte ao PR e revise o novo commit em **Files changed**.
4. Repita o processo até ficar satisfeito.

## Revise a funcionalidade de jogos relacionados

1. Abra o PR cuja mensagem seja semelhante a **Show related games on the game details page**.
2. Selecione **Files changed** e revise o código gerado.
3. Confira o helper em `src/lib/`, os testes e a página de detalhes.
4. Aprove os workflows caso estejam aguardando aprovação.

Você pode mudar para a branch do Copilot em um codespace:

```bash
git fetch origin
git checkout <branch-name>
```

## Revise os recursos de acessibilidade

1. Abra o PR cujo título seja semelhante a **Add high contrast mode to website**.
2. Selecione **Files changed**.
3. Revise:
   - os componentes de alternância;
   - o uso de `localStorage`;
   - as alterações de CSS e tema;
   - atributos de acessibilidade, como ARIA;
   - o JavaScript/TypeScript que controla os modos.

4. Aprove os workflows aguardando execução e confirme que as verificações passam.
5. Opcionalmente, execute o aplicativo na branch criada pelo Copilot e teste o modo de alto contraste e o modo claro no navegador.

## Exercício opcional

Delegue outros itens do backlog ao agente de nuvem:

- criar um formulário de interesse;
- implementar paginação;
- adicionar validação e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Ao longo das lições, você:

- examinou os arquivos de instruções;
- atribuiu issues ao agente de nuvem;
- criou e usou um agente personalizado de acessibilidade;
- monitorou e orientou sessões;
- revisou e iterou sobre pull requests.

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
