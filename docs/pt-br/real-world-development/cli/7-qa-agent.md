---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que reúna requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automáticas e o Playwright MCP para observar a experiência de filtragem em um navegador. Agora você reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você vai:

- explorar como um agente personalizado trabalha com instruções, skills e ferramentas MCP;
- criar e examinar um perfil reutilizável de garantia de qualidade;
- selecionar o agente de QA e revisar suas conclusões com base na issue de filtragem.

## Cenário

A Tailspin Toys deseja uma revisão consistente dos requisitos, da qualidade do código, das verificações automáticas, da cobertura de testes e do comportamento no navegador antes de abrir um pull request (PR). Um agente personalizado pode coordenar esse processo de QA e fornecer um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve a finalidade do agente, suas instruções e as ferramentas disponíveis. Neste workshop, você definirá uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

As personalizações que você usou têm funções diferentes. As instruções do repositório descrevem os padrões da equipe. A skill `quality-checks` reúne verificações repetíveis. O Playwright MCP fornece ferramentas de navegador. O perfil de QA indica ao Copilot como usar esses recursos para avaliar os requisitos e informar suas conclusões. Ele não substitui esses recursos nem exige outra conversa.

## Crie o perfil de QA

Antes de abrir o PR da funcionalidade, você pedirá ao Copilot que crie um perfil reutilizável de QA. O perfil definirá tanto as verificações realizadas quanto os limites que o agente deve respeitar.

1. Retorne ao Codespace e confirme que a conversa da filtragem está no modo Interactive.
2. Peça ao agente padrão que crie o novo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecione o perfil

Antes de usar o novo agente, revise o perfil para confirmar que o Copilot capturou o fluxo de QA e os limites pretendidos. Isso impede que um agente incompleto ou amplo demais altere a funcionalidade quando você deseja apenas verificá-la.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. O `description` é obrigatório; `name` é opcional, mas incluí-lo dá ao agente um nome de exibição claro.
3. Leia as instruções do perfil e confirme que o QA começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa o Playwright MCP.
4. Confirme que o QA informa evidências de apoio, pede autorização antes de alterar código de implementação e não confirma alterações nem abre pull requests.
5. Se o perfil gerado deixar de contemplar alguma dessas responsabilidades ou limites, peça ao agente padrão que o revise antes de continuar.

## Execute o QA a partir da issue

O Copilot CLI carrega os agentes do projeto quando uma conversa é iniciada. Retome a mesma conversa da filtragem depois de criar o perfil e selecione o QA para que ele use a issue e as decisões de planejamento já presentes no contexto.

1. Ative o agente com o seguinte prompt:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como você acabou de criar o agente, ele pode não aparecer na lista de agentes disponíveis. Ele está presente, e o comando acima o ativará.

2. Use o prompt a seguir para pedir ao agente de QA que revise a funcionalidade:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. O agente de QA começará a trabalhar!
4. Leia o relatório fornecido após concluir o trabalho!

## Resumo e próximos passos

Você adicionou uma função especializada reutilizável ao fluxo e revisou o trabalho dela. Nesta lição, você:

- explorou como um agente personalizado trabalha com instruções, skills e ferramentas MCP;
- criou e inspeccionou um perfil reutilizável de garantia de qualidade;
- selecionou o agente de QA e revisou suas conclusões com base na issue de filtragem.

Agora a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação estão prontos para revisão. Em seguida, você [reunirá tudo em um PR da funcionalidade e usará o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
