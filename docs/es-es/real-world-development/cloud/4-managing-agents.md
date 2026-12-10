---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste al agente de GitHub Copilot en la nube que asumiera tres tareas distintas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente está diseñado para funcionar de forma asincrónica y autónoma, seguir las tareas sigue siendo importante.

Dispones de varias herramientas para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas, explorar las operaciones realizadas e incluso dirigir una sesión en curso para orientarla.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube.
- dirigirás una sesión activa para solicitar una funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo vio que sería buen momento para añadir también un modo claro. Como ya se estaba actualizando el estilo del sitio y añadiendo controles de alternancia, parecía lógico incluir esta funcionalidad. Quieres dirigir el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas del agente de GitHub Copilot en la nube

Vamos a ver el estado actual de todas las tareas asignadas al agente de GitHub Copilot en la nube.

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el panel izquierdo. Deberías ver las tareas que has asignado a Copilot, entre ellas:
   - Actualizar la documentación de tu base de código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las acciones realizadas por Copilot. Pueden incluir:
   - Extraer el código del repositorio.
   - Crear el entorno de Copilot.
   - Configurar servidores MCP.
   - Realizar los pasos necesarios para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos pueden variar según el estado del trabajo de Copilot y el enfoque utilizado.

4. Observa también el panel de solicitudes de incorporación de cambios que aparece a la derecha. Permite ver la PR y los archivos modificados para una supervisión adicional.

## Dirige al agente en la nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el control de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la incorporación del modo de alto contraste. El título exacto variará según el nombre que utilice Copilot y el estado actual del trabajo.

   ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha completado la configuración y comenzado el trabajo. Verás mensajes parecidos a los siguientes.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade la siguiente indicación:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de pantalla de la tarea del agente en la nube en la página de agentes con el cuadro de diálogo Steer active session while Copilot is working resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo de trabajo.

## Deja que Copilot haga su trabajo

Como antes, Copilot se pondrá a trabajar en la tarea actualizada. Incorporará la nueva solicitud a su flujo después de completar el paso concreto en el que estaba trabajando cuando enviaste el mensaje.

Como antes, esto tardará varios minutos, así que es buen momento para hacer una pausa y reflexionar sobre todo lo que has aprendido y explorado hasta ahora.

## Resumen y próximos pasos

Este ejercicio ha explorado la página de agentes de Copilot, tu centro principal para supervisar y orientar las tareas del agente de GitHub Copilot en la nube. Desde este centro de control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o aportar indicaciones adicionales.

Has explorado estos conceptos:

- usar Mission control y la página de agentes para supervisar las tareas del agente en la nube.
- redirigir una sesión activa para solicitar funcionalidades adicionales.

Mientras Copilot termina el trabajo sobre las funciones de accesibilidad, podemos pasar a [iterar sobre las solicitudes de incorporación de cambios que creó][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] | [Siguiente ejercicio: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
