---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Construye, verifica y entrega dos cambios de Tailspin Toys mientras aprendes los modos de Copilot CLI, las personalizaciones, las herramientas MCP y la automatización de solicitudes de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** incorpora GitHub Copilot a tu terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas, todo desde la línea de comandos, para que puedas mantener el flujo sin cambiar a un editor gráfico.

Sigue un único flujo de trabajo de Tailspin Toys: prepara el proyecto, instala Copilot CLI, añade una mejora de valoraciones y crea una primera solicitud de incorporación de cambios. Después, plantea el cambio de filtrado con el modo Plan, constrúyelo con Autopilot, guía a Copilot con instrucciones personalizadas, ejecuta las comprobaciones con una habilidad y valida el resultado con Playwright MCP. Por último, crea un agente de control de calidad, revisa y fusiona el cambio y explora herramientas avanzadas de la CLI.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y tu codespace |
| [1. Instalación de Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI |
| [2. Añade valoraciones con estrellas][ex2] | Primer cambio | Muestra las valoraciones existentes y el valor alternativo |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica la funcionalidad y revísala en modo interactivo |
| [4. Orienta a Copilot con instrucciones personalizadas][ex4] | Contexto | Actualiza las instrucciones y aplícalas al filtrado |
| [5. Personaliza una habilidad de comprobaciones][ex5] | Comprobaciones repetibles | Modifica el informe y ejecuta las comprobaciones del proyecto |
| [6. Valida con Playwright MCP][ex6] | Observación en el navegador | Configura MCP y observa el filtrado |
| [7. Crea y utiliza un agente de control de calidad][ex7] | Requisitos y cobertura | Reúne evidencia de verificación |
| [8. Crea y fusiona la solicitud de incorporación de cambios][ex8] | Revisión y fusión | Revisa el cambio completo y utiliza Agent Merge |
| [9. Herramientas avanzadas de CLI][ex9] | Funciones de CLI | Explora contexto, modelos, uso compartido y delegación |
| [10. Repaso y próximos pasos][ex10] | Resumen | Repasa el flujo de trabajo y los recursos adicionales |
| [Opcional: incorpora Foundry][foundry] | Agentes hospedados | Prepara un modelo, crea y despliega el concierge y conéctalo al sitio web en tres módulos |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Conocimientos básicos de operaciones de terminal/línea de comandos
- [ ] Git instalado y configurado

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que utiliza este taller, así que puedes completar con él todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, asegúrate de que tu administrador haya habilitado Copilot CLI.

## Primeros pasos

**[Empieza con el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[foundry]: 8-foundry-agent/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
