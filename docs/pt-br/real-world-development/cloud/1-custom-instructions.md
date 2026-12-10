---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser realizada de uma maneira específica ou há informações de contexto que o Copilot deve conhecer, esse contexto precisa estar acessível. Os [arquivos de instruções][instruction-files] mostram não apenas *o que* você quer que o Copilot faça, mas *como* deseja que ele faça.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- adicionar um novo padrão global em `.github/copilot-instructions.md`.

> [!NOTE]
> Ao contrário dos percursos do VS Code e da CLI, você não executará um prompt de antes/depois aqui — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência das instruções mais adiante neste percurso, ao revisar os pull requests produzidos pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como toda boa equipe de desenvolvimento, a Tailspin Toys possui um conjunto de diretrizes e requisitos para suas práticas de desenvolvimento:

- a camada de dados sempre precisa de testes unitários;
- a interface deve usar tema escuro e ter aparência moderna;
- a documentação deve ser adicionada ao código na forma de comentários TSDoc;
- um bloco de comentários deve ser acrescentado ao início de cada arquivo descrevendo sua finalidade.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações certas para realizar as tarefas de acordo com as práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso pode ajudar a direcionar o Copilot a sugestões e trechos de código mais relevantes. Você pode especificar convenções de programação, bibliotecas e até tipos de comentários. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos em tarefas pontuais.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **todas** as solicitações relacionadas ao repositório;
- `.github/instructions/*.instructions.md`, usados para orientar tarefas ou tipos de arquivo específicos.

> [!NOTE]
> No IDE, arquivos de instruções são usados na geração de código pelo Copilot Chat, não no preenchimento automático ou nas sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.

## Examine os arquivos de instruções deste projeto

O repositório já inclui um arquivo central `.github/copilot-instructions.md` e uma coleção de `*.instructions.md` para várias tarefas.

1. Abra `.github/copilot-instructions.md`.
2. Observe **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e examine as instruções para Astro, Drizzle, testes e outros tipos de arquivo.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
5. Abra `.github/instructions/drizzle.instructions.md` e revise como ele referencia outros arquivos de instruções e arquivos existentes do projeto.

> [!NOTE]
> A seção **Code formatting requirements** documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicione um novo padrão ao repositório

Crie uma branch:

```bash
git checkout -b custom-instructions-cloud
```

Em `.github/copilot-instructions.md`, abaixo dos padrões existentes na seção **Code formatting requirements**, adicione:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve `copilot-instructions.md`.

## Confirme, envie e mescle a atualização

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Abra um pull request da branch `custom-instructions-cloud` para `main` no GitHub e mescle-o.

> [!TIP]
> Você pode confirmar diretamente em `main` se preferir. A etapa da branch reproduz como isso seria feito em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto de arquivos de instruções e adicionou um novo padrão global a `.github/copilot-instructions.md`. Esse padrão será exercitado nos pull requests que o agente de nuvem cria nas próximas lições.

Continue no [Exercício 2 - Agente de nuvem do GitHub Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
