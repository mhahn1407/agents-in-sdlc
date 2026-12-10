---
title: "Lección 4 - Orienta a Copilot con instrucciones personalizadas"
description: "Explora las instrucciones del repositorio, añade un estándar de documentación y aplícalo al código de filtrado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El contexto es fundamental cuando trabajas con IA generativa. Si una tarea debe realizarse de una manera concreta, quieres que Copilot tenga esas indicaciones disponibles. Los [archivos de instrucciones][instruction-files] describen no solo *qué* código quieres, sino *cómo* debe estructurarse. Ahora que has creado el filtrado, explorarás las instrucciones que Copilot utilizó, añadirás un estándar de documentación y lo aplicarás al código.

En esta lección:

- explorarás cómo las instrucciones del repositorio y los archivos de instrucciones con ámbito de ruta llegan al agente.
- actualizarás el archivo de instrucciones para garantizar que se sigan los estándares de codificación.
- comprobarás el efecto de los archivos de instrucciones en el código.

## Escenario

Como corresponde a una empresa de desarrollo responsable, Tailspin Toys cuenta con directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- Los comentarios deben explicar la intención y las decisiones no evidentes, en lugar de repetir el código.
- Las funciones exportadas en `db/` y `src/lib/` deben documentar su propósito, sus parámetros y sus valores de devolución con TSDoc/JSDoc, incluida una dependencia `db` inyectable cuando proceda.
- Los componentes reutilizables de Astro deben documentar sus contratos `Props`, y los comentarios deben mantenerse actualizados cuando cambie el código relacionado.
- Deben mantenerse las indicaciones existentes de formato y lint.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas conforme a las prácticas destacadas.

## Archivos de instrucciones

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot, de modo que pueda entender mejor tu estilo de código y tus requisitos. Esta función permite orientar a Copilot para obtener sugerencias y fragmentos de código más pertinentes. Puedes especificar las convenciones de código preferidas, las bibliotecas e incluso los tipos de comentarios que quieres incluir. Puedes crear instrucciones para todo el repositorio o para tipos de archivos específicos y proporcionar contexto a nivel de tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`: un único archivo de instrucciones que se envía a Copilot en **todas** las solicitudes realizadas en el repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes.
- Los archivos `.github/instructions/*.instructions.md`, que ofrecen directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Otros formatos de instrucciones y su compatibilidad varían según el entorno. Consulta la [referencia de compatibilidad de instrucciones personalizadas][custom-instructions-support] antes de depender de un formato concreto.

## Explora los archivos de instrucciones personalizadas de este proyecto

Para empezar, el proyecto inicial ya incluye una serie de archivos de instrucciones. Vamos a explorar qué contiene antes de realizar cambios y observar su efecto.

1. Vuelve a tu Codespace.
2. En el editor de Codespaces, no en el terminal, abre `.github/copilot-instructions.md`.
3. Explora el archivo y observa la breve descripción del proyecto y sus indicaciones de programación. Estas instrucciones se aplican a todas las interacciones con Copilot en este repositorio.
4. Abre la carpeta `.github/instructions` y explora los archivos. Verás instrucciones para archivos de Astro, la capa de datos Drizzle, las pruebas y otros elementos.
5. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` en la parte superior: establece un patrón global que determina a qué archivos se aplican las instrucciones.
6. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y archivos existentes del proyecto. Esto permite dividir conjuntos de instrucciones extensos en archivos reutilizables más pequeños y indicar a Copilot qué ejemplos debe seguir.

## Actualiza los archivos de instrucciones según las indicaciones del equipo

Los archivos existentes son un buen punto de partida, pero todavía falta algo. Vamos a modificar el archivo principal `copilot-instructions.md` para garantizar que el nuevo TypeScript generado incluya comentarios TSDoc.

1. En `.github/copilot-instructions.md`, localiza la sección titulada **Code formatting guidance**, que debería encontrarse alrededor de la línea 35.
2. Añade lo siguiente como último elemento:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

El archivo se guardará automáticamente.

## Utiliza las indicaciones actualizadas

Copilot CLI carga las instrucciones del repositorio al iniciar una conversación. Después de guardar las instrucciones actualizadas, sal de la conversación y reanuda el trabajo de filtrado para que Copilot comience con las nuevas indicaciones sin perder el contexto de la funcionalidad.

1. Si la conversación de filtrado sigue abierta, introduce `/exit` para cerrarla. Copilot CLI guarda las conversaciones automáticamente.
2. Desde la raíz del repositorio, en la rama `game-filters-cli`, reanuda la conversación guardada:

   ```bash
   copilot --resume
   ```

   Si se solicita, selecciona la conversación de filtrado y confirma que la rama `game-filters-cli` está activada.
3. Pide a Copilot que aplique las indicaciones actualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Introduce `/diff` y lee los archivos TypeScript modificados. Observa los comentarios TSDoc recién generados y confirma que describen el código con precisión.

## Resumen y próximos pasos

Has explorado cómo Copilot CLI obtiene contexto de los archivos de instrucciones y has aplicado un nuevo estándar a tu funcionalidad. En concreto:

- exploraste cómo las instrucciones del repositorio y los archivos de instrucciones con ámbito de ruta llegan al agente.
- actualizaste el archivo de instrucciones para garantizar que se sigan los estándares de codificación.
- comprobaste el efecto de los archivos de instrucciones en el código.

A continuación, [personalizarás y ejecutarás la habilidad reutilizable quality-checks][next-lesson] para garantizar que el lint y las pruebas se ejecuten de forma coherente.

## Recursos

- [Añade instrucciones personalizadas para Copilot CLI][instruction-files]
- [Compatibilidad de instrucciones personalizadas][custom-instructions-support]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
