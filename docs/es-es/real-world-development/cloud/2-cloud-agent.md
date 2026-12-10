---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Las organizaciones suelen tener deuda técnica: problemas de seguridad sin resolver, código heredado que debe actualizarse o solicitudes de funcionalidades que llevan tiempo en la lista de trabajo. El agente de GitHub Copilot en la nube puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, genera una PR en borrador preparada para que la revise una persona.

Explorarás los siguientes aspectos:

- personalizar el entorno para generar código.
- garantizar operaciones seguras.
- la importancia de incidencias claramente delimitadas.
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere reducir parte de su deuda técnica. Los desarrolladores que crearon la primera versión dejaron una documentación incompleta. Como primer paso, quieren añadir comentarios TSDoc a las funciones exportadas de la aplicación.

El equipo de diseño también quiere mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre títulos relacionados de la misma categoría para facilitar la navegación. Todavía no necesita una implementación pulida, solo una versión utilizable para probar la experiencia de usuario.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano como lo haría una persona. Igual que con un desarrollador humano, se puede [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador, prepara un entorno y comienza a trabajar.

## Asigna la tarea de documentación

1. Ve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues** y después **New issue**.
3. Selecciona **Blank issue**.
4. Establece el título en `Code lacks documentation`.
5. Establece la descripción en:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecciona **Create** y, a continuación, **Assign to Copilot**.

Cuando Copilot termine, revisa la PR. Supervisa la lista de tareas, el progreso y el botón **View session**. Copilot puede tardar varios minutos en preparar el entorno y completar la tarea.

## Añade una sección de juegos relacionados

1. Crea otra incidencia con el título `Show related games on the game details page`.
2. Utiliza esta descripción:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. Crea la incidencia y selecciónala para Copilot.

Copilot creará otra sesión y otra PR en segundo plano. No necesitas supervisarla continuamente; puedes continuar con las demás actividades del taller y revisarla cuando esté completa.

> [!CAUTION]
> Las tareas deben tener un alcance claro. Aunque una operación parezca sencilla, puede resultar compleja al entrar en el código existente. Trata al agente como a un compañero de programación con IA y proporciona límites concretos.

## Resumen y próximos pasos

Has asignado a Copilot dos tareas reales: mejorar la documentación y crear una sección de juegos relacionados. El agente trabaja de forma asincrónica y genera solicitudes de incorporación de cambios para que tú puedas revisarlas.

A continuación, [crearás y utilizarás agentes personalizados][next-lesson].

## Recursos

- [Acerca del agente de GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente ejercicio: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
