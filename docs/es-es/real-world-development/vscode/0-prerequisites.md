---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de comenzar los ejercicios de VS Code, debes preparar el entorno. Crearás tu propia copia del repositorio Tailspin Toys, iniciarás un [Codespace][codespaces] y comprobarás que GitHub Copilot Chat esté activo en el editor.

## Configura el repositorio del taller

Para crear una copia del repositorio con el código que utilizarás, crearás una instancia a partir de la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios para el taller.

1. En una ventana nueva del navegador, visita la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu propia copia seleccionando el botón **Use this template** y, después, **Create a new repository**.

   ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si participas en un evento dirigido por GitHub o Microsoft, sigue las indicaciones de los mentores. En caso contrario, crea el repositorio en una organización en la que tengas acceso a GitHub Copilot.

   ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**organization-or-user-name/repository-name**); la necesitarás más adelante.

> [!NOTE]
> **Tu lista de trabajo ya está preparada**
>
> Al crear el repositorio a partir de la plantilla, se crea automáticamente una lista de trabajo de incidencias de GitHub. Trabajarás con esas incidencias a lo largo del taller; no tendrás que crearla tú.

## Crea un Codespace

A continuación, utilizarás un Codespace para completar los ejercicios.

[GitHub Codespaces][codespaces] es un entorno de desarrollo alojado en la nube que permite escribir, ejecutar y depurar código desde el navegador. Incluye un IDE completo con compatibilidad con varios lenguajes, extensiones y herramientas.

1. Ve al repositorio recién creado.
2. Selecciona el botón verde **Code**.
   ![Selecciona el botón Code](../../../_images/ex0-code-button.png)
3. Selecciona la pestaña **Codespaces** y el botón **+** para crear un Codespace.
   ![Crea un Codespace nuevo](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> Volverás al Codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller puede ejecutarse dentro de un Codespace o de un [contenedor de desarrollo][dev-containers] local. Ambos garantizan que el entorno tenga todos los requisitos previos necesarios. Si prefieres ejecutarlo localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te indique.

## Utiliza GitHub Copilot Chat y el modo agente

Para acceder al modo agente de GitHub Copilot Chat, necesitas tener instalada la extensión GitHub Copilot Chat. Si utilizas un GitHub Codespace, esta extensión ya debería estar disponible.

> [!TIP]
> Si no tienes instalada la extensión GitHub Copilot Chat, puedes [instalarla desde Visual Studio Code Marketplace][copilot-chat-extension]. También puedes abrir la vista Extensiones de Visual Studio Code, buscar **GitHub Copilot Chat** y seleccionar **Install**.

Después de instalar la extensión, es posible que debas autenticarte con tu cuenta de GitHub.

1. Vuelve al Codespace.
2. Si no ves Copilot Chat a la derecha del editor, selecciona el icono **Copilot Chat** en la parte superior del Codespace.
3. Escribe un mensaje como «Hello world» en la ventana de Copilot Chat y pulsa <kbd>Enter</kbd>.
4. Si todavía no estás autenticado, sigue las instrucciones para iniciar sesión con tu cuenta de GitHub.

   ![Ejemplo del cuadro de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

## Resumen

¡Enhorabuena! Has creado una copia del repositorio del taller y has preparado un Codespace que utilizarás al empezar a escribir código.

## Siguiente paso

Vamos a poner Copilot a trabajar. Continúa con el [Ejercicio 1 - Instrucciones personalizadas][next-lesson], donde le enseñarás las convenciones del proyecto.

## Recursos

- [Información general sobre GitHub Codespaces][codespaces]
- [Crea un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
