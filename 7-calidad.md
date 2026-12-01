# 7. Métricas y Control de Calidad — Tienda en Línea de Artesanías (Caso 21)

## Criterios de calidad
- **Cero credenciales en código:** Ningún secreto, *token* o contraseña aparece en el repositorio ni en archivos de configuración versionados.
- **Operación sin interfaz gráfica:** Todo el flujo corre de forma automatizada en la nube sin requerir intervención manual en pantalla.
- **Cobertura de dos paqueterías:** Ambos transportistas (`Carrier A` y `Carrier B`) cuentan con consulta y mapeo de estados verificados.
- **Manejo de fallos y trazabilidad:** Los errores de red o respuestas inesperadas quedan registrados y no detienen el resto del procesamiento.

## Métricas de seguimiento
- **Porcentaje de guías normalizadas sin error:** Meta del 100 % en estados válidos.
- **Tasa de ejecuciones completadas sin intervención manual:** Meta mayor al 99 %.
- **Auditoría de secretos:** 0 hallazgos de credenciales expuestas en el historial del repositorio.
