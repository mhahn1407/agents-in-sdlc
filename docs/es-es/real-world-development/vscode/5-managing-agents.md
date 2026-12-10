---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] |
|:--|

En el modo agente, Copilot trabaja de forma autónoma: explora el código, propone cambios, modifica archivos y ejecuta comandos. Copilot Chat muestra cada llamada a una herramienta y cada edición para que puedas revisar los diff y aceptar o rechazar cambios individuales.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real.
- revisarás y aceptarás las modificaciones propuestas.
- dirigirás la sesión para añadir un control de modo claro.

## Escenario

El agente está implementando el modo de alto contraste y el equipo ha solicitado también un modo claro. Dirigirás la misma conversación para ampliar el trabajo sin empezar desde cero.

## Supervisa el progreso

1. Vuelve a Copilot Chat.
2. Observa las lecturas de archivos, las ediciones y los comandos solicitados.
3. Cuando aparezca un diff:
   - selecciona **Keep** para aceptarlo;
   - selecciona **Undo** para revertirlo y pedir al agente que haga otra revisión.
4. Abre el indicador **Files changed** para ver todos los archivos modificados.

> [!NOTE]
> Si una llamada requiere permiso, revisa el comando y selecciona **Allow** solo si te parece apropiado.

## Añade el modo claro

Envía esta indicación de seguimiento:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

El agente continuará desde el contexto existente y propondrá cambios para el modo claro. Revisa cada diff y utiliza **Keep** o **Undo**.

Si la dirección no te convence, puedes detener el trabajo con **Stop** y enviar una indicación aclaratoria.

## Revisa el conjunto de cambios

1. Abre la vista **Source Control** de VS Code.
2. Revisa todos los archivos modificados.
3. Confirma que se mantienen los patrones de accesibilidad: atributos ARIA, navegación por teclado, HTML semántico y persistencia en almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios.

## Resumen y próximos pasos

Has supervisado y dirigido una sesión activa, aceptado o rechazado archivos y utilizado indicaciones de seguimiento sin perder el contexto.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Uso del modo agente][agent-mode]

---

| [← Ejercicio anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
