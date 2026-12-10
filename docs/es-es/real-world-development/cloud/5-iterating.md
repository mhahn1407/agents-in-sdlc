---
title: "Ejercicio 5: Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisión del trabajo

A lo largo de este taller has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Has pedido a Copilot que documente el código, cree una funcionalidad de juegos relacionados y aplique funciones de accesibilidad. Vamos a revisar los cambios y, si es necesario, proporcionar comentarios para mejorar el trabajo.

### Escenario

Los fundamentos del diseño de software y de DevOps no cambian por la incorporación de IA generativa. Siempre debemos revisar el código generado y seguir el proceso normal de DevOps. Con esto en mente, revisaremos las sugerencias de GitHub Copilot para la documentación, los juegos relacionados y las funciones de accesibilidad.

## Seguridad y agente de GitHub Copilot en la nube

Como el agente en la nube realiza sus tareas de forma asincrónica y sin supervisión directa, existen determinadas restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions, donde crea un entorno efímero y separado.
- Los flujos de trabajo de GitHub Actions necesitan la aprobación de una persona antes de ejecutarse.
- El [acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por revisar la primera solicitud de incorporación de cambios generada por el agente en la nube para añadir documentación.

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests**.
3. Abre la solicitud titulada `Add missing documentation` o una descripción similar.

> [!NOTE]
> Si Copilot todavía está trabajando, la solicitud contendrá la etiqueta **[WIP]**. Espera a que termine, lo que puede tardar unos minutos.

4. Selecciona la pestaña **Files changed** y revisa los cambios.
5. Comprueba los comentarios TSDoc, las convenciones de TypeScript y los encabezados de comentarios añadidos a partir de los archivos de instrucciones.

> [!NOTE]
> Puede aparecer una advertencia indicando que Copilot está bloqueado por un cortafuegos. Es un comportamiento esperado: Copilot tiene acceso limitado a recursos externos de forma predeterminada.

6. Si los flujos de trabajo están esperando aprobación, selecciona **Approve and run workflows**.

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es un proceso unidireccional. Puedes etiquetarlo en comentarios, como harías con otros miembros del equipo, o en comentarios sobre líneas concretas del código.

Algunas solicitudes posibles son:

- Añadir encabezados de comentario en la parte superior de cada archivo.
- Añadir comentarios TSDoc a archivos TypeScript y Astro.
- Crear un README que describa la estructura de la aplicación Astro.

1. Añade un comentario que solicite una modificación y etiqueta a **@copilot**.
2. Selecciona **View session** para observar el nuevo trabajo de Copilot.
3. Cuando Copilot complete los cambios, revisa el nuevo confirmación en la pestaña **Files changed**.

Pide tantas iteraciones como sean necesarias. Cuando estés satisfecho, convierte la PR de borrador a lista para revisión y fusionala en `main`.

## Revisa la funcionalidad de juegos relacionados

1. Vuelve a tu repositorio.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR cuyo título sea similar a `Show related games on the game details page`.
4. Revisa los archivos modificados y, si la funcionalidad necesita ajustes, solicita cambios mediante comentarios.
5. Aprueba y ejecuta los flujos de trabajo si están a la espera.
6. Opcionalmente, cambia a la rama de Copilot en tu Codespace y ejecuta una prueba manual.

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

## Revisa las funciones de accesibilidad

Finalmente, revisa las funciones de accesibilidad implementadas mediante el agente personalizado:

- El control de modo de alto contraste.
- El control de modo claro solicitado después.
- El uso de almacenamiento local para conservar las preferencias.
- Los cambios de CSS y estilos.
- Los atributos de accesibilidad, como las etiquetas ARIA y la navegación por teclado.
- El código que gestiona el cambio de modo.

Si observas un problema de accesibilidad, puedes etiquetar a **@copilot** en un comentario para solicitar cambios.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregarle elementos reales de la lista de trabajo y dedicarte a otra tarea. Puedes crear más incidencias y asignarlas a Copilot:

- Crear un formulario de interés de patrocinadores en la página de detalles del juego.
- Implementar paginación en la lista de juegos.
- Añadir validación de entrada y gestión de errores a las funciones de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estos ejercicios:

- inspeccionaste los archivos de instrucciones de este repositorio.
- asignaste incidencias al agente de GitHub Copilot en la nube.
- creaste y utilizaste un agente personalizado de accesibilidad.
- utilizaste la página de agentes como centro de control.
- revisaste y iteraste sobre las solicitudes de incorporación de cambios.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas de configuración del agente en la nube][cloud-agent-best-practices]
- [Configuración del cortafuegos del agente en la nube][agent-firewall]

---

| [← Ejercicio anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
