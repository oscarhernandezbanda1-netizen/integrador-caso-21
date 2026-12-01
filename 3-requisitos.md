# 3. Requisitos del Sistema — Tienda en Línea de Artesanías (Caso 21)

## Requisitos funcionales (RF)
- **RF-01 (Registro de pedidos y guías):** Registrar cada pedido con su identificador, datos de envío, paquetería asignada (Carrier A o Carrier B) y número de guía.
- **RF-02 (Consulta automatizada en dos paqueterías):** Consultar periódicamente en la nube el estado de envío en la paquetería correspondiente mediante su servicio o API.
- **RF-03 (Normalización de estados):** Traducir los estados devueltos por cada paquetería a un estado unificado (`Pendiente`, `En tránsito`, `En reparto`, `Entregado`, `Incidencia`).
- **RF-04 (Notificación de cambios):** Disparar notificaciones automáticas cuando cambie el estado del envío o se detecte una incidencia.
- **RF-05 (Consulta de estado consolidado):** Exponer o guardar el estado actualizado de cada orden para que el flujo o consulta posterior lea el último estatus sin depender de una pantalla manual.

## Requisitos no funcionales (RNF)
- **RNF-01 (Sin interfaz de usuario — No UI):** El sistema opera completamente en segundo plano en la nube (eventos, tareas programadas o *webhooks*), sin requerir interfaz gráfica ni interacción humana directa durante su ejecución.
- **RNF-02 (Seguridad sin credenciales quemadas):** Prohibido escribir contraseñas, *tokens* o llaves de API en el código o en archivos subidos al repositorio; se gestionan mediante variables de entorno o gestor de secretos de la nube.
- **RNF-03 (Disponibilidad y resiliencia):** Reintentos automáticos ante fallos temporales o *timeouts* de las APIs de las dos paqueterías sin perder registros.
- **RNF-04 (Trazabilidad y auditoría):** Registrar fecha/hora, paquetería consultada y resultado de cada ejecución automatizada.
