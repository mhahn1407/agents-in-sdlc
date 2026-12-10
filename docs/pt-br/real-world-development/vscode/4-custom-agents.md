---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] permitem criar assistentes especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento específico do domínio.

Cada agente é definido por um arquivo Markdown com frontmatter YAML contendo pelo menos `name` e `description`, seguido por um prompt que define comportamento e responsabilidades.

### Agentes personalizados comparados a skills

Agentes personalizados e [skills][agent-skills-concept] têm pontos em comum, mas desempenham funções diferentes: o agente personalizado é o profissional que executa o trabalho, enquanto as skills são ferramentas que ele pode usar.

## Cenário

A Tailspin Toys quer implementar um modo de alto contraste que as pessoas possam ativar e desativar. Como a acessibilidade é essencial, você usará um agente personalizado para gerar a funcionalidade.

Neste exercício, você vai:

- revisar um agente personalizado existente;
- usar o agente de acessibilidade no Copilot Chat.

## Revise o agente de acessibilidade

1. Retorne ao codespace e crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abra `.github/agents/accessibility.md`.
3. Observe os campos `name` e `description` no frontmatter.
4. Revise responsabilidades, boas práticas, exemplos e armadilhas comuns.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios no frontmatter.

## Use o agente no Copilot Chat

O VS Code mostra os agentes personalizados definidos em `.github/agents` no menu de agentes.

1. Abra o Copilot Chat e selecione **Agent**.
2. Selecione o **Accessibility agent** no menu.
3. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Revise as alterações propostas no chat e no conjunto de arquivos modificados.

## Resumo

Você usou um agente personalizado para implementar uma funcionalidade de acessibilidade e viu como ele orienta o Copilot.

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
