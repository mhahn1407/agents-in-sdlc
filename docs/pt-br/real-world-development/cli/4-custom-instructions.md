---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma maneira específica, essa orientação deve estar disponível para o Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas *qual* código você deseja, mas *como* ele deve ser estruturado. Agora que você criou a filtragem, vai explorar as instruções usadas pelo Copilot, adicionar um padrão de documentação e aplicá-lo ao código.

Nesta lição, você vai:

- explorar como instruções do repositório e arquivos de instruções com escopo de caminho chegam ao agente;
- atualizar o arquivo de instruções para garantir que os padrões de código sejam seguidos;
- observar o impacto dos arquivos de instruções no código.

## Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys possui um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento:

- Comentários devem explicar intenção e decisões não óbvias, em vez de apenas repetir o código.
- Funções exportadas em `db/` e `src/lib/` devem documentar sua finalidade, parâmetros e valores de retorno com TSDoc/JSDoc, incluindo um argumento `db` injetável quando houver.
- Componentes Astro reutilizáveis devem documentar seus contratos de `Props`, e os comentários devem permanecer atuais quando o código relacionado mudar.
- O conteúdo existente de orientação de formatação e lint deve ser preservado.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações certas para executar as tarefas de acordo com as práticas destacadas.

## Arquivos de instruções

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso pode ajudar a obter sugestões e trechos de código mais relevantes. Você pode especificar convenções de programação, bibliotecas e até tipos de comentários que deseja incluir no código. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos em tarefas específicas.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo de instruções enviado ao Copilot em **todas** as solicitações relacionadas ao repositório. Ele deve conter informações do projeto relevantes para a maioria das solicitações.
- `.github/instructions/*.instructions.md`, arquivos que fornecem orientações sobre linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Outros formatos e níveis de suporte de instruções variam conforme o ambiente. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explore os arquivos de instruções personalizados deste projeto

Para começar, o projeto inicial já inclui um conjunto de arquivos de instruções. Vamos examinar o que já existe antes de fazer uma alteração e observar o impacto.

1. Retorne ao Codespace.
2. No editor do Codespaces, mas não no terminal, abra `.github/copilot-instructions.md`.
3. Explore o arquivo, observando a breve descrição do projeto e suas orientações de código. Essas instruções se aplicam a todas as interações com o Copilot neste repositório.
4. Abra a pasta `.github/instructions` e explore os arquivos. Observe que existem instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
5. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob que determina a quais arquivos as instruções se aplicam.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e arquivos existentes do projeto. Isso permite dividir conjuntos maiores de instruções em arquivos menores e reutilizáveis e apontar o Copilot para exemplos a seguir.

## Atualize os arquivos de instruções de acordo com a orientação da equipe

Os arquivos existentes são um bom começo, mas ainda há uma lacuna. Vamos modificar o arquivo central `.github/copilot-instructions.md` para garantir que comentários TSDoc sejam adicionados ao novo TypeScript gerado.

1. Em `.github/copilot-instructions.md`, localize a seção intitulada **Code formatting guidance**, que deve ficar por volta da linha 35.
2. Adicione o seguinte como último item da lista:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente.

## Use a orientação atualizada

O Copilot CLI carrega as instruções do repositório quando uma conversa é iniciada. Depois de salvar as instruções atualizadas, saia da conversa e retome a conversa da filtragem para que o Copilot comece com a nova orientação sem perder o contexto da funcionalidade.

1. Se a conversa da filtragem ainda estiver aberta, digite `/exit` para fechá-la. O Copilot CLI salva as conversas automaticamente.
2. Na raiz do repositório, com a branch `game-filters-cli` ativa, retome a conversa salva:

   ```bash
   copilot --resume
   ```

   Se solicitado, selecione a conversa da filtragem e confirme que a branch `game-filters-cli` está ativada.
3. Peça ao Copilot que aplique a orientação atualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Digite `/diff` e revise os arquivos TypeScript alterados. Observe os novos comentários TSDoc e confirme que eles explicam o código com precisão.

## Resumo e próximos passos

Você explorou como o Copilot CLI obtém contexto dos arquivos de instruções e aplicou um novo padrão à funcionalidade. Especificamente, você:

- explorou como instruções do repositório e arquivos de instruções com escopo de caminho chegam ao agente;
- atualizou o arquivo de instruções para garantir que os padrões de código sejam seguidos;
- viu o impacto dos arquivos de instruções no código.

Em seguida, você [personalizará e executará a skill reutilizável `quality-checks`][next-lesson] para garantir que lint e testes sejam executados de forma consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
