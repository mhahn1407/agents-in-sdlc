---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una funcionalidad pequeña al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para integrarse en el flujo de trabajo existente de una organización y ayudarnos a crear lo correcto de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso de desarrollo típico con agentes: partirás de una incidencia para generar una nueva funcionalidad, comprobarás que el código sea válido y que la funcionalidad se comporte como se espera y, por último, la fusionarás correctamente en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama a medida que avances por el flujo de trabajo de la funcionalidad. Normalmente tendrías ramas o solicitudes de incorporación de cambios distintas para los distintos tipos de archivos, pero aquí tomaremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una nueva conversación con Copilot desde una incidencia de GitHub.
- definirás los requisitos en el modo Plan.
- implementarás la nueva funcionalidad con el modo Autopilot.
- revisarás el código.
- validarás manualmente la funcionalidad en un navegador reenviado.

Mientras continúas con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación mediante MCP, crearás un agente de control de calidad y abrirás la solicitud de incorporación de cambios de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan limitar los juegos por categoría y editor. La incidencia de la pila de trabajo describe la funcionalidad, pero algunos detalles, como la combinación de categorías, deben acordarse antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación limitada con Autopilot.

## Contexto

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos; de hecho, los hace todavía más importantes. La mayoría de los equipos siguen un flujo parecido a este:

1. Partir de una incidencia registrada que describa qué hay que hacer.
2. Crear un plan de lo que se debe construir.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Fusionar el código una vez revisado y cuando la integración continua haya finalizado correctamente.

> [!NOTE]
> Los detalles exactos varían según el equipo y la organización, pero la mayoría sigue una versión del esquema anterior.

Al mantener este enfoque estándar, te aseguras de que el código generado por IA cumpla los requisitos y pase por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánta autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar de modo:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tu intervención antes de continuar.
- **Plan**: el agente crea primero un plan y no puede modificar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y realiza iteraciones hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y luego utiliza Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de comenzar el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de las valoraciones con estrellas está fusionada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las teclas de dirección para seleccionar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

Observa que la indicación comienza ahora con `#7` o un número similar. El carácter `#` permite incorporar al contexto una incidencia o una solicitud de incorporación de cambios de GitHub.

## Planifica la funcionalidad de filtrado

La planificación te permite definir cómo implementar una funcionalidad o realizar una tarea antes de entregársela a Copilot. Para cualquier tarea compleja conviene dedicar un poco de tiempo a planificar. Vamos a cambiar al modo Plan y pedir a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador situado debajo de la indicación muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente indicación:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot se pondrá a elaborar el plan. Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacerte preguntas sobre cómo deben funcionar las capacidades de filtrado. Respóndelas según tus preferencias. ¡Aquí no hay respuestas incorrectas!
4. Cuando el plan esté terminado, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba Autopilot

Con el plan escrito y revisado, ya puedes implementarlo. Vamos a dejar que Copilot haga su trabajo con Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta considerar que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en la versión que tengas instalada.
2. Confirma que el indicador de modo situado debajo de la indicación muestra **Autopilot**.
3. Observa cómo Copilot trabaja con el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias que faltan o de un conflicto de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Cuando se genera el código, hay que revisarlo antes de fusionarlo, igual que cualquier otro código. Vamos a revisar el código y ejecutar el sitio para asegurarnos de que todo funcione correctamente.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` y revisa la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones que tomaste durante la planificación.
4. Cuando hayas revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

Vale, el código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como antes y abrir el sitio desde el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones que acordaste en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo que inició.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una funcionalidad. En esta lección:

- iniciaste una nueva conversación con Copilot desde una incidencia de GitHub.
- definiste los requisitos en el modo Plan.
- implementaste la nueva funcionalidad con el modo Autopilot.
- revisaste el código.
- validaste manualmente la funcionalidad en un navegador reenviado.

A continuación, profundizaremos un poco más en la generación de código y comprobaremos que siga las prácticas documentadas mediante las [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
