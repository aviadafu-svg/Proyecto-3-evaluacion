# Contexto Activo (Active Context)

## Estado Actual
Estamos iniciando la fase de desarrollo técnico de la "Autoescuela de Sistemas 3". Tras definir la visión del producto y las reglas de arquitectura, el foco actual es la creación de la interfaz base y el primer set de preguntas.

## Tarea en Curso
* **Inicialización de Componentes**: Creación del archivo `src/components.js`.
* **Definición de Preguntas**: Preparación del set de datos inicial (Hardware, Linux, Redes).

## Próximos Pasos Inmediatos
1. Generar la función `createQuestionCard(questionData)` en `components.js`.
2. Crear la lógica de orquestación en `app.js` para renderizar la primera pregunta.
3. Implementar el marcador de aciertos (ScoreBoard).

## Decisiones Recientes
* Se ha decidido utilizar **Módulos ES6** para la comunicación entre archivos.
* La lógica de validación de respuestas residirá en `app.js` para mantener los componentes puros.