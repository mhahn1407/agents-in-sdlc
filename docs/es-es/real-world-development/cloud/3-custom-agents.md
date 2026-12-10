---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados adaptados a tareas o ámbitos concretos del flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones centradas, buenas prácticas, patrones de código y conocimientos específicos del dominio que le ayuden a realizar determinados tipos de trabajo con más eficacia. Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que haga cumplir las pautas [WCAG][wcag], un agente de seguridad que siga prácticas de código seguro o un agente de pruebas que mantenga patrones de pruebas coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` del proyecto o de forma global en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos `name` y `description`, seguido de una indicación Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades del agente

Existe cierta coincidencia lógica entre los agentes personalizados y las [habilidades del agente][agent-skills-concept]. Ambos se definen principalmente con archivos Markdown y indican a una IA cómo realizar operaciones. La forma más clara de diferenciarlos es: un **agente personalizado** es el trabajador y las **habilidades** son sus herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para coordinar habilidades, e incluso otros agentes, como parte de su trabajo. En este taller, el agente personalizado de accesibilidad revisa y actualiza el sitio conforme a las directrices de accesibilidad; como parte de ese trabajo puede invocar habilidades como una habilidad de flujo de trabajo de solicitudes de incorporación de cambios o una que ejecute y gestione pruebas.

> [!NOTE]
> No existe una única forma «correcta» de crear un agente personalizado. Como ocurre con cualquier herramienta de IA, prueba e itera para encontrar lo que funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio explorarás:

- cómo se definen los agentes personalizados.
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys se ha comprometido a garantizar que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes de los usuarios indican que algunos consideran difícil leer el tema oscuro actual debido al contraste insuficiente entre el texto y el fondo. Para resolver este problema de accesibilidad, el equipo de diseño ha solicitado una implementación de modo de alto contraste que las personas puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres garantizar que esta función se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado de accesibilidad para ti. Vamos a revisar su contenido para entender cómo orientará a Copilot.

Vuelve a tu Codespace y revisa el archivo del agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Después, revisa las siguientes secciones:
   - Responsabilidades principales al generar código para un sitio web accesible.
   - Buenas prácticas de accesibilidad.
   - Ejemplos de código HTML, CSS y JavaScript.
   - Una lista de errores y problemas habituales.

## Crea y asigna una incidencia

Mission control es la ubicación central desde la que trabajas con todos los agentes de tu entorno. Puedes asignar tareas a Copilot cloud agent, supervisarlas e incluso redirigirlas y proporcionar indicaciones adicionales. Vamos a empezar asignando una tarea para crear el modo de alto contraste a Copilot.

1. Ve a tu repositorio.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de creación.
4. Selecciona **Blank issue** para crear la nueva incidencia.
5. Establece el título en `Add high contrast mode to website`.
6. Establece la descripción en:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecciona **Create** para crear la incidencia.
8. En la parte derecha, selecciona **Assign to Copilot** para abrir el cuadro de diálogo de asignación.
9. Selecciona **Accessibility agent** en la lista de agentes personalizados.

   ![Captura de pantalla de la asignación al agente en la nube, con el agente personalizado y Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecciona **Assign**.
11. Copilot comenzará a trabajar en la tarea en segundo plano.

## Resumen y próximos pasos

Este ejercicio ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot: asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes convertir la experiencia y los estándares de tu equipo en agentes reutilizables que orientan a Copilot para realizar determinados tipos de trabajo con más eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados.
- cómo asignar una tarea a un agente personalizado.

Mientras Copilot implementa el modo de alto contraste, podemos pasar a [supervisar y dirigir la sesión del agente][next-lesson] desde Mission control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparación para utilizar agentes personalizados en tu organización][org-custom-agents]
- [Preparación para utilizar agentes personalizados en tu empresa][enterprise-custom-agents]

---

| [← Ejercicio anterior: Agente de GitHub Copilot en la nube][previous-lesson] | [Siguiente ejercicio: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
