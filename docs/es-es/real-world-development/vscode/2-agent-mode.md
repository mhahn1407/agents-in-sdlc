---
title: "Ejercicio 2 - Añadir nuevas funcionalidades con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones de una aplicación suelen afectar a varios archivos y operaciones, como pruebas y depuración. El modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes, realizar cambios coordinados y ejecutar las comprobaciones necesarias.

> [!NOTE]
> El modo agente trabaja dentro del IDE y ofrece ciclos de comentario rápidos. El agente en la nube trabaja de forma asincrónica y se comunica mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás a:

- explorar el proyecto y localizar los archivos necesarios.
- implementar una funcionalidad en la interfaz y la capa de datos.
- revisar los cambios y las pruebas antes de fusionarlos.

## Escenario

A medida que crece la lista de juegos, quieres permitir el filtrado por categoría y editor. Ya añadiste un ayudante de editores en el ejercicio anterior. Ahora completarás el filtrado con el modo agente.

## Ejecuta el sitio de Tailspin Toys

La aplicación es un único proyecto Astro que representa páginas HTML estáticas en el momento de compilación. Las páginas consultan una base de datos SQLite local mediante Drizzle desde el frontmatter. Los ayudantes reutilizables están en `src/lib/`.

1. Vuelve a tu Codespace y vuelve a `main`.
2. Crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicia el sitio:

   ```bash
   npm run dev
   ```

4. Abre `http://localhost:4321` desde el terminal.

## Revisa la lista de trabajo

1. Selecciona **Agent** en Copilot Chat.
2. Selecciona un modelo disponible, por ejemplo **Claude Sonnet 4.5**.
3. Pide a Copilot que muestre y priorice las incidencias del repositorio:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

## Revisa los archivos de instrucciones

Abre `.github/instructions/ui.instructions.md` y revisa:

- la arquitectura.
- los principios de diseño de componentes, facilidad de prueba y accesibilidad.
- las instrucciones específicas de Astro, Tailwind CSS y Drizzle.

> [!TIP]
> Las rutas de los archivos de instrucciones son relativas a la ubicación del propio archivo, lo que permite reutilizar directrices y dividir conjuntos complejos en partes manejables.

## Implementa el filtrado

La funcionalidad requiere varios cambios:

- completar la lógica de filtrado en `src/lib/`.
- añadir o actualizar pruebas.
- actualizar la página de listado de juegos.
- hacer que todas las pruebas finalicen correctamente.

1. Inicia un chat nuevo o continúa la conversación actual.
2. Añade el archivo de instrucciones `ui`.
3. Comprueba que **Agent** sigue seleccionado.
4. Envía:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Observa cómo Copilot explora los archivos, modifica el código y ejecuta las pruebas.
6. Selecciona **Continue** si Copilot solicita permiso para ejecutar pruebas.
7. Revisa los cambios generados. Copilot puede corregir errores iterando entre código y pruebas.
8. Vuelve al navegador y prueba el filtrado por categoría y editor.
9. Cuando estés satisfecho, selecciona **Keep**.

> [!CAUTION]
> Siempre debes revisar el código generado por Copilot o cualquier herramienta de IA.

## Resumen y próximos pasos

Has utilizado el modo agente para implementar una funcionalidad en varias partes del proyecto y revisar las pruebas. A continuación, [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson].

## Exploración opcional: paginación

Como la lista de juegos crecerá, puede ser necesario añadir paginación. Pide a Copilot que implemente la paginación siguiendo las instrucciones existentes y decide si el usuario podrá elegir el tamaño de página o si será fijo.

## Recursos

- [Modos Ask, Edit y Agent de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
