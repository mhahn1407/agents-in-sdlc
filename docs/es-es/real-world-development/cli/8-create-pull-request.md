---
title: "Lección 8 - Crea y fusiona la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas conjuntamente; después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad y las pruebas se han guardado en una sola rama. Es momento de revisarlos conjuntamente y abrir una solicitud de incorporación de cambios. Tú fusionaste personalmente la solicitud de incorporación de cambios de las valoraciones con estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la funcionalidad, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente de control de calidad en varias solicitudes de incorporación de cambios. Para simplificar el taller, hemos mantenido todo el flujo de trabajo de filtrado y calidad en una conversación y una rama, y todo ese trabajo irá a esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- revisarás el cambio completo de la funcionalidad y la evidencia de verificación.
- crearás la PR del filtrado.
- activarás Agent Merge solo después de la revisión y confirmarás que se ha fusionado la PR.

## Escenario

A lo largo del flujo de trabajo de filtrado has utilizado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante de la PR, pero mantener bajo el control del desarrollador la autorización de la fusión.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de incorporación de cambios. Cuando lo activas, Copilot se ocupa de los elementos que bloquean la PR: corrige las comprobaciones fallidas de integración continua (CI), responde a los comentarios de revisión y realiza un rebase cuando sea necesario; después, activa la fusión automática de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado tú mismo **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide que está listo antes de activar Agent Merge.

## Utiliza Agent Merge para gestionar la PR

Con todo el código creado, vamos a revisarlo conjuntamente, crear la PR y dejar que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una PR nueva con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya finalizado correctamente, realizará la fusión.
7. Comprueba que aparece un mensaje de Copilot parecido a: «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite aprobaciones obligatorias, protecciones de rama, colas de fusión, configuración del repositorio ni permisos que falten. Si está bloqueado, lee el motivo indicado y completa manualmente la fusión revisada cuando tu repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación, y ahora el proceso de solicitudes de incorporación de cambios. En concreto:

- aprendiste qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión.
- inspeccionaste el cambio completo de la funcionalidad y la evidencia de verificación.
- creaste la PR del filtrado.
- activaste Agent Merge solo después de la revisión y confirmaste que se había fusionado la PR.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestiona solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
