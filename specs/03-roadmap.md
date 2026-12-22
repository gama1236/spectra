# 03 — Roadmap

## Fase 0: definición
- [x] Definir propósito educativo.
- [x] Elegir primer entorno de experimentación.
- [ ] Confirmar límites y métricas.
- [ ] Elegir nombre definitivo.

## Fase 1: observador
- Crear entorno Python.
- Capturar pantalla/ventana.
- Mostrar y guardar capturas de prueba.
- Medir FPS y latencia.
- No controlar teclado ni mouse.

**Salida:** observador estable y reproducible.

## Fase 2: percepción
- Detectar regiones de interfaz.
- Leer texto y números seleccionados.
- Construir estado JSON.
- Medir precisión y confianza.

**Salida:** el agente describe correctamente lo que ve.

## Fase 3: decisiones sin ejecución
- Definir objetivos simples.
- Crear máquina de estados.
- Proponer acciones simuladas.
- Registrar por qué eligió cada acción.

**Salida:** decisiones explicables sin tocar el juego.

## Fase 4: control limitado
- Probar primero en una aplicación de prueba propia.
- Añadir parada inmediata y límites de acción.
- Ejecutar una acción reversible por vez.
- Verificar el resultado visual.

**Salida:** ciclo percepción-decisión-acción-verificación en un entorno controlado.

## Fase 5: experimentación en juego
- Revisar reglas del servidor y del juego antes de automatizar.
- Mantener las pruebas dentro de usos permitidos.
- Empezar con observación y pruebas supervisadas.

## Métricas
Latencia de captura/percepción, precisión de detección, estados identificados correctamente, acciones verificadas con éxito, falsos positivos e intervenciones manuales.
