---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Modo agente][previous-lesson] · [Siguiente ejercicio: Agentes personalizados →][next-lesson]

Ya has creado la funcionalidad de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. Conectarás el **servidor MCP de Playwright** y permitirás que Copilot controle un navegador real para probarla.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP).
- añadirás el servidor MCP de Playwright a tu espacio de trabajo.
- pedirás a Copilot que pruebe manualmente el filtrado en el navegador.
- publicarás la rama y abrirás una solicitud de incorporación de cambios.

## ¿Qué es Model Context Protocol (MCP)?

Model Context Protocol (MCP) permite a Copilot comunicarse con herramientas y servicios externos. Los servidores MCP actúan como puentes entre el agente y esas herramientas.

Entre los servidores MCP habituales están:

- **[Servidor MCP de GitHub][github-mcp-server]**: permite gestionar repositorios, incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: permite automatizar un navegador con Playwright.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Revisa el código fuente, verifica el editor y considera las implicaciones de seguridad antes de utilizar uno.

## Revisa la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en el espacio de trabajo.

1. Abre `.vscode/mcp.json`.
2. Deberías ver configurado el servidor `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

## Añade el servidor MCP de Playwright

1. Añade una entrada `playwright` junto a `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Guarda el archivo.

El servidor `github` es remoto, mientras que `playwright` se ejecuta localmente mediante `npx`. La opción `--headless` permite ejecutar el navegador sin una ventana visible.

## Inicia y autoriza el servidor

VS Code inicia los servidores MCP a demanda.

1. En `.vscode/mcp.json`, selecciona la acción **Start** sobre la entrada `playwright`.
2. Si VS Code solicita que confíes en el servidor, revisa la configuración y confirma.

## Prueba el filtrado

Con el servidor conectado y la aplicación ejecutándose, pide a Copilot que pruebe la funcionalidad:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot abrirá el navegador, seguirá los pasos e informará de lo observado. Compara el resultado con los criterios de aceptación de la incidencia y pide correcciones si algo no funciona.

## Publica la rama y crea una solicitud de incorporación de cambios

1. Abre el panel **Source Control**.
2. Revisa los cambios realizados por Copilot y selecciónalos para preparar el confirmación.
3. Genera un mensaje de confirmación y selecciona **Publish**.
4. Inicia un chat nuevo y pide a Copilot que cree la PR para la rama actual.
5. Abre el enlace generado y revisa la solicitud, pero todavía no la fusiones.

## Resumen y próximos pasos

En este ejercicio:

- aprendiste qué es MCP y cómo amplía Copilot.
- añadiste el servidor MCP de Playwright.
- utilizaste el navegador para probar el filtrado.
- publicaste la rama y abriste una solicitud de incorporación de cambios.

A continuación, [crearás un agente personalizado][next-lesson] para optimizar tareas especializadas como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué se habla tanto de él][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
