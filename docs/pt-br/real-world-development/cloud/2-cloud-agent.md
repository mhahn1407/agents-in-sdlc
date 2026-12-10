---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Há poucas organizações que não lidam com dívida técnica. Ela pode aparecer como problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de funcionalidades que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma totalmente autônoma. Depois que conclui o trabalho, ele cria um PR em rascunho pronto para revisão de uma pessoa desenvolvedora. Assim, é possível delegar tarefas tediosas e acelerar o desenvolvimento.

Neste exercício, você explorará com o agente de nuvem:

- como personalizar o ambiente de geração de código;
- como garantir que as operações sejam executadas com segurança;
- a importância de issues com escopo claro;
- como atribuir issues ao Copilot.

## Cenários

A Tailspin Toys precisa resolver parte da dívida técnica. Os contratados responsáveis pela primeira versão do site deixaram a documentação em péssimo estado — ou, mais precisamente, praticamente inexistente. Como primeiro passo, a equipe quer adicionar comentários TSDoc a todas as funções exportadas da aplicação.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Ela quer que a página de detalhes de cada jogo mostre jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Não é necessário um design definitivo; basta algo utilizável para testes de aceitação da experiência. Essa funcionalidade ainda bloqueia o trabalho, mas existem issues de prioridade maior no momento.

## Introdução ao agente de nuvem

O [agente de nuvem do GitHub Copilot][copilot-agents] pode executar tarefas em segundo plano, como faria uma pessoa desenvolvedora. Assim como em uma colaboração humana, isso pode ser feito de várias formas, inclusive [atribuindo uma issue do GitHub ao Copilot][assign-issue]. Após a atribuição, o Copilot cria um pull request em rascunho, prepara um ambiente e começa a trabalhar.

## A importância de instruções bem definidas

Não há mágica no GitHub Copilot: o raciocínio continua sendo necessário. Até operações aparentemente simples podem ter complexidade. Por isso, [defina o escopo das tarefas com cuidado][cloud-agent-best-practices]. Trate o agente como um colega de programação com IA: trabalhe em etapas, aprenda, faça experimentos e adapte a abordagem.

## Instruções personalizadas neste repositório

Antes de atribuir trabalho ao agente de nuvem, examine os arquivos de instruções já incluídos no repositório:

- `.github/copilot-instructions.md`, em especial a seção **Code standards**;
- `.github/instructions/unit-tests.instructions.md`, observando como o frontmatter `applyTo` limita as instruções a arquivos `**/*.test.ts`.

## Configure o ambiente

O agente de nuvem usa GitHub Actions para preparar o ambiente. O laboratório já contém `.github/workflows/copilot-setup-steps.yml` para instalar Node.js, dependências, navegadores do Playwright e preparar o banco SQLite.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

O workflow contém um único job chamado `copilot-setup-steps`, executado antes o Copilot começar a trabalhar. O disparador `workflow_dispatch` permite executar o workflow manualmente pela guia **Actions**.

## Adicione documentação

1. Navegue até o repositório no GitHub.
2. Crie uma issue com título `Code lacks documentation`.
3. Use como descrição:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. Selecione **Assign to Copilot** e atribua a issue.
5. Abra o PR criado e revise o trabalho.

## Adicione jogos relacionados

1. Crie uma issue chamada `Show related games on the game details page`.
2. Use os seguintes requisitos:

   - adicione em `src/lib/` um helper que retorne outros jogos da mesma categoria, excluindo o jogo atual;
   - mostre uma seção **Related games** na página de detalhes;
   - trate o caso em que não existam jogos relacionados;
   - crie testes unitários para o novo helper;
   - execute todos os testes antes de criar o PR.

3. Atribua a issue ao Copilot.

## Resumo

Você configurou o ambiente, atribuiu issues ao agente de nuvem e viu como ele planeja e trabalha de forma assíncrona.

## Recursos

- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Boas práticas de ambiente do agente de nuvem][cloud-agent-best-practices]
- [Sobre o agente de nuvem do Copilot][copilot-agents]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
