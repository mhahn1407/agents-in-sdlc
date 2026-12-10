---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] permitem criar assistentes especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções focadas, melhores práticas, padrões de código e conhecimento de domínio que orientem determinados tipos de trabalho.

Os agentes personalizados têm seu próprio contexto e podem orquestrar skills e até outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site de acordo com as diretrizes de acessibilidade.

## Cenário

A Tailspin Toys quer implementar um modo de alto contraste que as pessoas possam ativar ou desativar e que também considere preferências de tema.

## Revise o agente de acessibilidade

1. Retorne ao codespace e abra `.github/agents/accessibility.md`.
2. Observe os campos `name` e `description` no frontmatter.
3. Examine responsabilidades, práticas de acessibilidade, exemplos de HTML/CSS/JavaScript e armadilhas comuns.

## Crie e atribua uma issue

1. Navegue até o repositório.
2. Selecione **Issues** e **New issue**.
3. Crie uma issue intitulada `Add high contrast mode to website`.
4. Use a descrição:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Selecione **Assign to Copilot**.
6. Selecione o agente **Accessibility** e atribua a issue.

## Resumo

Você definiu uma tarefa para o agente personalizado e viu como seu perfil orienta o trabalho assíncrono.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
