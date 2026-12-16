---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para desarrollar el filtrado desde una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos con una función pequeña. Los cambios mayores necesitan un proceso más sólido. GitHub Copilot CLI puede adaptarse al flujo de trabajo de una organización para que se desarrollen las funciones adecuadas de la manera correcta. En esta lección y en las siguientes seguirás un proceso típico de desarrollo con agentes: partirás de una incidencia para definir una función, validarás el código y su comportamiento, y finalmente integrarás los cambios en el proyecto.

> [!NOTE]
> Continuarás el flujo de la función en la misma conversación y rama. Normalmente se usarían ramas o PR distintas para los diferentes tipos de archivo, pero simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- Iniciarás una conversación de Copilot a partir de una incidencia de GitHub.
- Definirás los requisitos en el modo Plan.
- Implementarás la función en el modo Autopilot.
- Revisarás el código.
- Validarás manualmente la función en un navegador reenviado.

Durante el trabajo también actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación MCP, crearás un agente QA y abrirás una PR para la función.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la función, pero antes de programar hay que acordar detalles como la combinación de categorías. Usarás el modo Plan para resolver esas decisiones y después autorizarás una implementación acotada con Autopilot.

## Antecedentes

Añadir agentes de programación con IA no cambia los fundamentos del desarrollo; los hace aún más importantes. Un flujo de trabajo habitual es:

1. Partir de una incidencia registrada que describa el cambio necesario.
2. Crear un plan de implementación.
3. Desarrollar y revisar el código.
4. Ejecutar pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Combinar el código cuando se haya revisado y se hayan superado las comprobaciones de integración continua.

> [!NOTE]
> Los detalles exactos dependen del equipo y de la organización, pero la mayoría de los procesos son variaciones de estos pasos.

Si sigues este enfoque, el código generado por IA cumplirá los requisitos y pasará por el mismo proceso de validación que el código escrito manualmente.

## Modos de conversación

El **modo de conversación** controla la autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para recorrer los modos:

- **Interactive**: trabajas con el agente. Propone cambios y espera tus indicaciones para continuar.
- **Plan**: primero crea un plan y no puede editar los archivos del proyecto.
- **Autopilot**: trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Parte de la incidencia

Antes de empezar a filtrar, vuelve al codespace y prepara el repositorio y el terminal.

1. Vuelve al codespace. Si está detenido, reinícialo.
2. Confirma que se ha combinado la PR de valoraciones por estrellas.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa dos veces <kbd>Tab</kbd> para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las flechas para resaltar **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia al mensaje y volver a la pestaña **Session**.

El mensaje empezará con `#7` (o un número parecido). `#` permite añadir al contexto una incidencia o PR de GitHub.

## Planifica el filtrado

La planificación permite acordar cómo implementar una función antes de delegar el trabajo. Es recomendable dedicar tiempo a planificar las tareas complejas.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para seleccionar el modo Plan. Confirma que el indicador debajo del mensaje muestre **Plan**.
2. Después de la referencia a la incidencia, escribe:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot explorará el proyecto y determinará el mejor enfoque.

3. Puede que Copilot haga preguntas sobre el filtrado. Respóndelas según tus preferencias; no hay una única respuesta correcta.
4. Cuando termine el plan, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandirlo.
5. Desplázate para revisar el plan.
6. Pide a Copilot que cambie las partes que no coincidan con tus decisiones.

## Autoriza Autopilot

Ya has redactado y revisado el plan. Ahora puedes usar Autopilot para implementarlo. Este modo permite que Copilot itere hasta considerar que la tarea está terminada.

1. Selecciona **Accept plan and build on autopilot (recommended)** o una opción con nombre similar en tu versión.
2. Comprueba que el indicador debajo del mensaje muestre **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o conflictos de puerto, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y valida la implementación

Como con cualquier código, revisa lo que ha generado Copilot antes de combinarlo. Examina el código y ejecuta el sitio.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para volver a Interactive. Comprueba que el indicador ya no muestre **Plan** ni **Autopilot**.
2. Escribe `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Cuando termines la revisión, pulsa <kbd>Esc</kbd> para salir de la vista diff.
5. Revisa las comprobaciones del proyecto y pide a Copilot que corrija los errores.

## Explora la nueva función

Inicia la aplicación como antes y ábrela mediante el puerto reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba los filtros por categoría, por editorial y las combinaciones que acordaste en el plan.
4. Comprueba que el reinicio y los resultados vacíos se comportan según la incidencia y tus decisiones.
5. Vuelve al codespace y pide a Copilot que detenga el servidor que inició.

## Resumen y siguientes pasos

Has usado distintos modos de conversación para desarrollar y revisar una función. En esta lección:

- Iniciaste una conversación de Copilot desde una incidencia de GitHub.
- Definiste los requisitos en el modo Plan.
- Implementaste la función en el modo Autopilot.
- Revisaste el código.
- Validaste manualmente la función en un navegador reenviado.

A continuación, aprenderás a generar código siguiendo las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
