# 2. Modelo de Negocio — Tienda en Línea de Artesanías (Caso 21)

## Contexto y problemática
Una tienda en línea especializada en artesanías mexicanas recibe pedidos de distintos puntos del país y gestiona sus envíos a través de **dos paqueterías** diferentes según el destino, peso y tarifa. Actualmente, la actualización manual de guías y el seguimiento de entregas provoca retrasos en la notificación al cliente, errores de captura y falta de visibilidad centralizada sobre el estado real de cada envío.

## Propuesta de valor
Automatizar por completo en la nube el ciclo de registro, consulta de rastreo y notificación del estado de los envíos entre las dos paqueterías y la tienda, operando sin interfaz gráfica (proceso *headless* / *backend* automatizado) y sin exponer credenciales en el código fuente.

## Actores involucrados
- **Cliente comprador:** Realiza el pedido en la tienda en línea y recibe notificaciones automáticas con su número de guía y actualizaciones de entrega.
- **Administrador de la tienda / Artesano:** Registra la orden despachada y consulta el estado consolidado de los envíos sin revisar portales manualmente.
- **Paqueterías (Carrier A y Carrier B):** Proveedores logísticos que exponen el estado del rastreo mediante sus APIs o servicios de consulta.
- **Sistema automatizado en la nube:** Orquestador sin interfaz gráfica que consulta ambas paqueterías, normaliza los estados y dispara alertas.

## Reglas de negocio principales
1. **Asignación dual de paquetería:** Cada pedido se vincula exactamente a una de las dos paqueterías autorizadas mediante su identificador de servicio y número de guía.
2. **Operación sin interfaz gráfica (No UI):** Toda la interacción ocurre mediante eventos, tareas programadas (*cron* / *webhooks*) y almacenamiento estructurado en la nube.
3. **Seguridad de credenciales:** Ninguna llave de API, *token* o contraseña puede quedar escrita en el código; todo se inyecta mediante variables de entorno o gestores de secretos.
4. **Trazabilidad de estados:** Los estados de ambas paqueterías se unifican en un catálogo estándar (`Pendiente`, `En tránsito`, `En reparto`, `Entregado`, `Incidencia`).
