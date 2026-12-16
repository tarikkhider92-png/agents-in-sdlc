---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido al agente de GitHub Copilot en la nube que realice tres tareas para mejorar la experiencia y añadir funciones. Aunque trabaja de forma autónoma y asíncrona, es importante poder supervisar sus tareas.

GitHub ofrece varias herramientas para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page]. Desde este centro puedes ver las tareas de los agentes que tienen solicitudes de incorporación de cambios abiertas, consultar las operaciones realizadas y orientar una sesión en curso.

En esta lección:

- Explorarás la página de agentes para supervisar las tareas del agente en la nube.
- Orientarás una sesión en curso para solicitar una función adicional.

## Escenario

Después de pedir al agente que cree un modo de alto contraste, el equipo decidió que también sería un buen momento para añadir un modo claro. Como ya se estaba actualizando el estilo del sitio y añadiendo controles de selección, pedirás al agente que incluya el modo claro además del modo de alto contraste.

## Revisa las tareas del agente en la nube

Consulta el estado de las tareas asignadas al agente:

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Examina las tareas que aparecen en los paneles principal e izquierdo. Deberías ver las tareas asignadas a Copilot, entre ellas:
   - Actualizar la documentación del código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio.
3. Selecciona una tarea en ejecución y revisa las acciones que ha realizado Copilot, por ejemplo:
   - Obtener el código del repositorio.
   - Preparar el entorno de trabajo.
   - Configurar servidores MCP.
   - Realizar otros pasos para completar la tarea.

> [!NOTE]
> Los pasos exactos varían según el estado de la tarea y el enfoque utilizado por Copilot.

4. Examina también el panel de solicitud de incorporación de cambios de la derecha. Permite consultar la PR y los archivos modificados.

## Orienta al agente en la nube

Ahora que has visto las tareas activas, pide a Copilot que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto depende del nombre que Copilot haya usado y del estado de la tarea.

    ![Sesión de accesibilidad en Mission Control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que termine la configuración y empiece a trabajar. Lo notarás cuando aparezcan mensajes parecidos a los siguientes.
3. En el cuadro **Steer active session while Copilot is working**, escribe este mensaje:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de la tarea del agente en la página de agentes, con el cuadro para orientar la sesión activa de Copilot resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el mensaje.
5. Observa cómo Copilot lo confirma y lo incorpora al flujo de trabajo.

## Deja que Copilot trabaje

Copilot continuará con la tarea actualizada. Incorporará la nueva solicitud cuando termine el paso que estaba ejecutando al recibir el mensaje.

Como en los ejercicios anteriores, el proceso tardará unos minutos. Aprovecha la espera para repasar lo que has aprendido.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el centro para supervisar y orientar las tareas del agente en la nube. Permite seguir las tareas activas y completadas, revisar el trabajo y redirigir una sesión en curso.

Has aprendido:

- A usar Mission Control y la página de agentes para supervisar las tareas.
- A redirigir una sesión en curso para pedir una función adicional.

Mientras Copilot termina los cambios de accesibilidad, puedes [iterar sobre las solicitudes de incorporación de cambios que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
