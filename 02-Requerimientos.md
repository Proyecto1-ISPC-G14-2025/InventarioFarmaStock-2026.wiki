
## Requerimientos funcionales


| Código | Descripción |
|--------|-------------|
| RF-1 | Registrar productos en stock (nombre, código de barras, categoría, laboratorio, precio, stock inicial, fecha de vencimiento) |
| RF-2 | Gestionar entradas y salidas de stock, actualizando el historial de movimientos |
| RF-3 | Consultar y filtrar inventario por nombre, código, categoría o lote |
| RF-4 | Generar alertas de stock bajo cuando un producto cae por debajo del mínimo definido |
| RF-5 | Generar reportes de stock y movimientos por fecha, categoría o proveedor |

## Requerimientos no funcionales

| Código | Descripción |
|--------|-------------|
| RNF-1 | Tiempos de respuesta menores a 2 segundos en búsquedas y reportes |
| RNF-2 | Control de acceso por roles: administrador, encargado de compras, cajero |
| RNF-3 | Backup automático de la base de datos cada 24 horas, disponibilidad ≥ 98% |
