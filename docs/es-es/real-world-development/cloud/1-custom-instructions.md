---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental al trabajar con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información de contexto, debes asegurarte de que esa información esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación, de modo que Copilot entienda no solo *qué* debe hacer, sino *cómo* debe hacerlo.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante las instrucciones personalizadas del repositorio y los archivos de instrucciones con ámbito de ruta.
- añadirás un nuevo estándar para todo el repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás una comparación directa antes/después: el agente de GitHub Copilot en la nube trabaja de forma asincrónica en incidencias de GitHub, por lo que el efecto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, al revisar las solicitudes de incorporación de cambios generadas por el agente en la nube.

## Archivos de instrucciones

### Escenario

Como corresponde a una empresa de desarrollo responsable, Tailspin Toys cuenta con directrices y requisitos para sus prácticas de desarrollo:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar el modo oscuro y tener un aspecto moderno.
- El código debe incluir documentación en forma de comentarios TSDoc.
- Cada archivo debe comenzar con un bloque de comentarios que describa su finalidad.

Mediante los archivos de instrucciones te asegurarás de que Copilot tenga la información adecuada para realizar las tareas conforme a estas prácticas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de código y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos de archivos específicos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud del repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes.
- `.github/instructions/*.instructions.md`, que puede proporcionar directrices para lenguajes, tipos de archivo o tareas concretas.

## Explora los archivos de instrucciones de este proyecto

Tómate un momento para leer los archivos de instrucciones incluidos con el repositorio. Hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas.

1. Abre `.github/copilot-instructions.md`.
2. Revisa su breve descripción del proyecto y secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre la carpeta `.github/instructions`.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`, que limita las instrucciones a los archivos que coincidan con `**/*.test.ts`.
5. Finalmente, abre `.github/instructions/drizzle.instructions.md` y revisa sus enlaces a otros archivos de instrucciones y archivos existentes del proyecto.

## Añade un nuevo estándar para el repositorio

La siguiente modificación consistirá en añadir una regla para todo el proyecto: la documentación deberá escribirse en el código mediante comentarios TSDoc y un encabezado de archivo.

1. Desde el terminal del Codespace, crea una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Reabre `.github/copilot-instructions.md`.
3. Localiza la sección **Code formatting requirements**.
4. Añade las siguientes líneas Markdown debajo de los estándares existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo.

> [!TIP]
> Las instrucciones a nivel de repositorio son adecuadas para estándares globales como esta regla de documentación. Los archivos `*.instructions.md` son mejores para lenguajes, tipos de archivo o tareas concretas.

## Confirma, envía y fusiona la actualización

El agente en la nube lee las instrucciones desde la rama a la que apunta la incidencia. Para que las instrucciones formen parte de `main`, debes publicar la modificación.

1. Prepara y confirma el cambio:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios de `custom-instructions-cloud` hacia `main` en github.com y fusiónala.

> [!TIP]
> Si prefieres trabajar directamente en `main` para este taller, puedes omitir la rama y confirmar los cambios directamente en `main`.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones y has añadido un nuevo estándar de todo el repositorio a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que genere el agente en la nube.

A continuación, [asignarás tu primera incidencia al agente de GitHub Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [Cinco consejos para escribir mejores instrucciones personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot — colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
