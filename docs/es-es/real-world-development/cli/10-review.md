---
title: "Lección 10 - Repaso y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo de trabajo continuo con Tailspin Toys. En concreto:

- preparaste un Codespace, instalaste Copilot CLI, exploraste el proyecto y encontraste la incidencia de filtrado preparada.
- añadiste valoraciones con estrellas, revisaste el resultado en un navegador reenviado y fusionaste manualmente tu primera solicitud de incorporación de cambios (PR).
- partiste de la incidencia de filtrado, definiste el enfoque en el modo Plan, lo construiste en el modo Autopilot y lo revisaste en el modo Interactive.
- orientaste al agente con instrucciones personalizadas, personalizaste la habilidad existente `quality-checks` y la utilizaste para ejecutar pruebas unitarias, lint y comprobaciones de tipos.
- añadiste el servidor de Model Context Protocol (MCP) de Playwright y lo utilizaste para explorar el filtrado en un navegador real.
- creaste y seleccionaste un agente personalizado de control de calidad (QA) para evaluar requisitos, cobertura, resultados de la habilidad y evidencia del navegador.
- revisaste el cambio completo de filtrado y autorizaste Agent Merge para la PR correspondiente.
- exploraste comandos de barra para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Lo que has publicado

El taller tiene dos hitos de PR, cada uno en su propia rama a partir de `main` actualizada:

1. **Valoraciones con estrellas:** muestra el `starRating` existente y un estado explícito de «sin valorar» en las tarjetas de juego.
2. **Flujo de trabajo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la funcionalidad, personaliza el informe de `quality-checks`, crea un perfil de control de calidad y añade las pruebas correspondientes.

Desde la planificación del filtrado hasta la apertura de su PR, utilizaste la misma conversación y rama. Combinamos ese trabajo en una sola PR para simplificar el taller.

## Distintos tipos de verificación

Comprobaste el código de varias formas: pruebas automatizadas, tu propia inspección en el navegador y la exploración del navegador realizada por Copilot mediante MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y presentó los resultados con el nuevo formato. El control de calidad reunió esos resultados con una revisión de los requisitos y la cobertura de las pruebas antes de crear la PR.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de control de calidad que no necesite nuevas pruebas puede ser correcta. Revisa el código y la evidencia antes de autorizar una fusión y actualiza la evidencia afectada después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot determinan su trabajo. En este taller, actualizaste las instrucciones, personalizaste una habilidad, creaste un perfil de control de calidad y configuraste un servidor MCP. Puedes reutilizar estas personalizaciones en distintas conversaciones y ajustarlas a medida que cambien las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especializadas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Relaciona el **modo y el modelo** con la tarea. Utiliza **Plan** para desarrollar un enfoque antes de crear, **Interactive** para mantenerte implicado en cambios centrados y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para modificaciones rutinarias y uno con más capacidad para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Explicar con claridad *qué* quieres construir, *por qué* y *cómo* cambia de forma significativa el resultado.

## Más aspectos que explorar

Ya has cubierto el flujo de trabajo principal. Algunas otras funciones de la CLI que merece la pena revisar:

- `/review` para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck` para hablar sobre un problema y obtener otra perspectiva.
- `/fleet` para organizar subtareas independientes en paralelo.
- `/worktree` para aislar una tarea independiente.
- `/delegate` para enviar una tarea a Copilot cloud agent.

## Próximos pasos

La mejor forma de mejorar con cualquier herramienta es seguir utilizándola. Úsala para código de producción, para proyectos personales y para esa pequeña aplicación que tienes en mente desde hace años pero nunca has llegado a crear. Comparte lo aprendido con tu equipo y aprende también de sus experiencias. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller de Copilot cloud agent][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personaliza Copilot CLI][customize-cli]
- [Gestiona solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
