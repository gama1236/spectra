# 02 — Arquitectura inicial

## Flujo
`Screen Capture → Perception → State Builder → Policy/Agent → Action Guard → Input Adapter → Verification`

## Componentes
1. **Screen Capture:** obtiene imágenes de pantalla o ventana. Tecnología candidata: `mss`.
2. **Perception:** extrae información visual. Candidatos: OpenCV, OCR y detección de objetos cuando sea necesario.
3. **State Builder:** transforma detecciones en un estado normalizado (`scene`, `visible_entities`, `ui_status`, `confidence`, `timestamp`).
4. **Agent / Policy:** decide el siguiente paso. Al inicio, máquina de estados y reglas explícitas; LLM opcional.
5. **Action Guard:** valida límites, permisos, cooldowns y condiciones de parada.
6. **Input Adapter:** encapsula teclado y mouse; tecnología candidata a validar.
7. **Verification:** compara el estado posterior con el resultado esperado y decide si continuar, reintentar o detenerse.

## Principio de diseño
El modelo de IA nunca envía directamente eventos al sistema operativo. Propone una acción estructurada; `Action Guard` la valida y el adaptador la ejecuta.

## Hardware de referencia
Windows 11, 32 GB RAM y NVIDIA RTX 4070. Se evaluarán modelos locales con Ollama, pero el primer prototipo no dependerá de un LLM.
