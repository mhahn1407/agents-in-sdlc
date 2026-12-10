---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Modo agente →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Los [archivos de instrucciones][instruction-files] permiten indicar a Copilot no solo *qué* código quieres, sino *cómo* debe estructurarse.

En este ejercicio:

- explorarás cómo el contexto del proyecto, las directrices de código y los estándares de documentación llegan a Copilot.
- generarás la primera parte de los datos de filtrado con las instrucciones actuales.
- añadirás un nuevo estándar a `.github/copilot-instructions.md`.
- volverás a ejecutar la misma indicación y observarás cómo el código adopta el nuevo estándar.
- confirmarás las instrucciones y la base del filtrado en `main`.

> [!CAUTION]
> El código generado puede diferir de los estándares establecidos. Copilot no es determinista. El objetivo es observar la tendencia después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

Tailspin Toys tiene directrices de desarrollo que incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar el modo oscuro y tener un aspecto moderno.
- El código debe incluir documentación TSDoc.
- Cada archivo debe tener un bloque de comentarios que describa su finalidad.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, aplicable a cada solicitud del repositorio.
- `.github/instructions/*.instructions.md`, aplicable a lenguajes, tipos de archivo o tareas específicas mediante `applyTo`.

> [!NOTE]
> Copilot Chat, Copilot CLI y el agente en la nube utilizan las instrucciones del repositorio y los archivos con ámbito de ruta cuando generan código.

## Explora las instrucciones del proyecto

1. Abre `.github/copilot-instructions.md` y revisa las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
2. Abre `.github/instructions` y observa las instrucciones de Astro, Drizzle, pruebas y otros ámbitos.
3. Abre `.github/instructions/unit-tests.instructions.md` y revisa su campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y observa sus enlaces a otros archivos de instrucciones y ejemplos del proyecto.

## Crea una rama

1. Crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utiliza Copilot Chat antes de actualizar las instrucciones

1. Selecciona **Agent** en el selector de agentes de Copilot Chat.
2. Abre `src/lib/publishers.ts`.
3. Envía la siguiente indicación:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Revisa el código generado y observa que no incluye comentarios TSDoc ni un encabezado de archivo.

## Añade un nuevo estándar

1. Abre `.github/copilot-instructions.md`.
2. Localiza **Code formatting requirements**, cerca de la línea 27.
3. Añade estas líneas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda el archivo.

## Vuelve a ejecutar la misma indicación

1. Inicia un chat nuevo en Copilot Chat.
2. Envía otra vez la misma indicación sobre `src/lib/publishers.ts`.
3. Comprueba que el archivo nuevo incluye un bloque de propósito y que la función incluye comentarios TSDoc con parámetros y valor de devolución.

## Confirma y crea la solicitud de incorporación de cambios

1. Comprueba el estado:

   ```bash
   git status
   ```

2. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. Pide a Copilot que encuentre la incidencia relacionada, cree la PR y la fusione en `main`.
4. Vuelve a `main` localmente y actualiza el código.

## Resumen y próximos pasos

Has utilizado instrucciones personalizadas para influir en el código generado y has preparado la base de los datos de filtrado. A continuación, [aplicarás estas instrucciones en el modo agente][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
