# 01 — Requisitos

## Requisitos funcionales
- **F-01 Captura:** capturar imágenes de pantalla o una ventana a frecuencia configurable.
- **F-02 Percepción:** identificar elementos relevantes: ventanas, texto, barras, botones y estados.
- **F-03 Estado:** convertir detecciones en una representación estructurada con confianza/incertidumbre.
- **F-04 Decisión:** seleccionar acciones a partir del estado, objetivo y reglas de seguridad.
- **F-05 Ejecución:** ejecutar acciones permitidas mediante un adaptador desacoplado.
- **F-06 Verificación:** comprobar visualmente si ocurrió el cambio esperado.
- **F-07 Recuperación:** si no puede confirmar el resultado, volver a observar o pedir intervención.
- **F-08 Observabilidad:** registrar estado, decisión, acción, resultado, duración y errores.
- **F-09 Parada:** mecanismo inmediato que impida nuevas acciones.

## Requisitos no funcionales
- Python como lenguaje inicial.
- Componentes desacoplados y testeables.
- Configuración externa; evitar valores mágicos.
- Ejecución local siempre que sea viable.
- Límites configurables de frecuencia, duración y acciones.
- No almacenar capturas sensibles innecesariamente.

## Criterios de aceptación del primer prototipo
- Captura una ventana o región de pantalla.
- Muestra la captura y permite inspeccionarla.
- Detecta al menos un elemento visual de prueba.
- Emite una descripción estructurada del estado.
- No ejecuta acciones reales todavía.
