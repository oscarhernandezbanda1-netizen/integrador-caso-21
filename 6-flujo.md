# 6. Flujo del Proceso Automatizado — Tienda en Línea de Artesanías (Caso 21)

## Secuencia de ejecución (Sin UI)
1. **Recepción del pedido despachado:** Se registra la orden con su identificador, paquetería asignada (`Carrier A` o `Carrier B`) y número de guía.
2. **Carga segura de credenciales:** El proceso en la nube lee llaves o *tokens* desde variables de entorno o gestor de secretos (nunca desde código).
3. **Consulta a la paquetería correspondiente:** Se consulta el estado del envío en `Carrier A` o `Carrier B` según corresponda.
4. **Normalización de estado:** El estado recibido se traduce al catálogo común (`Pendiente`, `En tránsito`, `En reparto`, `Entregado`, `Incidencia`).
5. **Actualización y notificación:** Se guarda el último estado y bitácora, y se dispara la notificación correspondiente si hubo cambio o incidencia.
