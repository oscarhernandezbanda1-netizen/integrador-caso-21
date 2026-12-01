# 4. Planos y Arquitectura — Tienda en Línea de Artesanías (Caso 21)

## Enfoque general
Arquitectura basada en eventos y tareas programadas en la nube, sin interfaz gráfica de usuario (sin UI), diseñada para consultar dos paqueterías externas, normalizar estados y registrar el avance de los envíos.

## Componentes principales
- **Entrada de pedidos y guías:** Recibe o lee los pedidos despachados con su guía y paquetería asignada (Carrier A o Carrier B).
- **Orquestador en la nube:** Ejecuta la lógica automatizada sin interfaz gráfica, resuelve credenciales desde variables de entorno o secretos y coordina las consultas.
- **Conectores de paquetería (2 carriers):** Consultan el estado de envío en cada proveedor logístico y devuelven su estatus nativo.
- **Normalizador y almacén de estado:** Convierte los estados de ambas paqueterías a un catálogo común y guarda el último estado y bitácora.
- **Módulo de notificaciones:** Envía avisos automáticos cuando cambia el estado o ocurre una incidencia.

## Seguridad y configuración
- Ninguna clave de API, *token* o contraseña se almacena en el código ni en archivos del repositorio.
- Toda configuración sensible se inyecta en tiempo de ejecución mediante variables de entorno o gestor de secretos en la nube.
