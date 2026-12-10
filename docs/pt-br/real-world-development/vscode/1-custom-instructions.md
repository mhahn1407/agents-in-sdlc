---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser executada de uma maneira específica ou há informações de contexto que o Copilot deve conhecer, esse contexto precisa estar acessível. Os [arquivos de instruções][instruction-files] são a maneira de fornecer essa orientação sobre a geração de código.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas e arquivos com escopo de caminho;
- gerar a primeira fatia de dados da filtragem com as instruções atuais;
- adicionar um novo padrão global em `.github/copilot-instructions.md`;
- executar novamente o mesmo prompt e observar o novo padrão no código gerado;
- confirmar a atualização das instruções e a fatia de filtragem.

> [!CAUTION]
> O código gerado pode divergir dos padrões definidos. O Copilot é probabilístico. O objetivo deste exercício é observar a tendência de mudança após atualizar as instruções, não obter uma correspondência caractere por caractere.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys possui diretrizes e requisitos:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar tema escuro e aparência moderna;
- a documentação deve ser adicionada ao código na forma de comentários TSDoc;
- um bloco de comentários deve ser adicionado ao início de cada arquivo descrevendo sua finalidade.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot. Elas podem definir convenções de código, bibliotecas e tipos de comentários. É possível criar instruções para todo o repositório ou para tipos de arquivos específicos.

Há dois tipos:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações do repositório;
- `.github/instructions/*.instructions.md`, que orientam tarefas ou tipos de arquivo específicos.

## Examine os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e examine as instruções para Astro, Drizzle, testes e outros tipos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
5. Abra `.github/instructions/drizzle.instructions.md` e revise os links para outras instruções e arquivos existentes.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Crie uma branch

```bash
git checkout -b custom-instructions
```

## Use o Copilot antes de atualizar as instruções

1. Abra o Copilot Chat e selecione **New Chat**.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no menu de agentes.
4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

Observe que o helper pode não conter comentários TSDoc ou cabeçalho de arquivo.

## Adicione um novo padrão

Em `.github/copilot-instructions.md`, abaixo dos padrões existentes, adicione:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo.

## Execute o mesmo prompt novamente

Envie o mesmo prompt em uma nova conversa. Observe que o arquivo proposto agora deve abrir com um bloco de comentários e incluir TSDoc.

## Confirme e envie

```bash
git status
git add .github/copilot-instructions.md src/lib/publishers.ts
git commit -m "Add doc comment standards and publishers helper foundation"
git push -u origin custom-instructions
```

## Crie e mescle o pull request

Peça ao Copilot que encontre a issue relacionada às instruções e crie um PR. Depois revise e mescle o PR em `main`.

## Resumo

Você viu como o Copilot usa arquivos de instruções e confirmou uma nova orientação em `.github/copilot-instructions.md`.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
