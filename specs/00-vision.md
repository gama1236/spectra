# 00 — Visión del proyecto

## Problema que exploramos
¿Cómo puede un agente de IA operar una interfaz gráfica usando lo que ve y las acciones disponibles, en lugar de depender de coordenadas y macros fijas?

## Visión
Spectra observa una pantalla, construye una representación de su estado, selecciona una acción, la ejecuta y verifica el resultado. Si la situación cambia o la acción falla, vuelve a observar y replantea el siguiente paso.

## Objetivos de aprendizaje
- Captura de pantalla y procesamiento de imágenes.
- Detección de elementos de interfaz y reconocimiento de estado.
- Agentes, planificación y máquinas de estados.
- Control de teclado y mouse.
- Memoria de corto plazo, registro de eventos y evaluación de resultados.

## Fuera de alcance inicial
- Un bot comercial o servicio para otros jugadores.
- Evasión de anti-cheat, detección o controles de seguridad.
- Automatización de farmeo, economía o progresión competitiva.
- Entrenar un modelo fundacional desde cero.

## Principios
1. Primero observar; después actuar.
2. Toda acción debe tener una razón y una condición de verificación.
3. Empezar con acciones reversibles y de bajo riesgo.
4. Mantener un mecanismo de parada inmediata.
5. Registrar decisiones para depurar el comportamiento.
6. Separar percepción, decisión y ejecución.
