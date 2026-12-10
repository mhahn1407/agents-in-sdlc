---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] permiten crear asistentes de IA especializados para tareas o ámbitos concretos. Se definen con archivos Markdown en `.github/agents` y pueden incluir instrucciones, buenas prácticas, patrones de código y conocimientos específicos del dominio.

Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que siga [WCAG][wcag], un agente de seguridad o un agente de pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Debes probarlo e iterar hasta que se adapte a tu entorno.

## Escenario

Tailspin Toys quiere garantizar que su plataforma sea accesible para todas las personas. El equipo de diseño ha solicitado un modo de alto contraste que las personas puedan activar y desactivar.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente.
- utilizarás ese agente en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

1. Vuelve al Codespace y crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Revisa el frontmatter YAML con `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios en el frontmatter.

4. Revisa las responsabilidades principales, las buenas prácticas, los ejemplos de HTML/CSS/JavaScript y los errores habituales.

## Utiliza el agente personalizado en Copilot Chat

VS Code muestra los agentes definidos en `.github/agents` en el selector de agentes de Copilot Chat.

1. Selecciona **Agent** si todavía no está seleccionado.
2. Abre el selector de agentes y selecciona **Accessibility agent**.
3. Envía esta indicación:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. Copilot explorará el código y propondrá cambios. Revisa cada archivo modificado y los comentarios de accesibilidad.

> [!NOTE]
> Copilot puede tardar varios minutos y modificar componentes Astro, estilos y pruebas.

## Resumen y próximos pasos

Has creado un flujo de trabajo especializado con un agente personalizado de accesibilidad. A continuación, [supervisarás y dirigirás su trabajo][next-lesson], revisando los cambios y añadiendo un control de modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

---

| [← Ejercicio anterior: Prueba de la funcionalidad con Playwright MCP][previous-lesson] | [Siguiente ejercicio: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
