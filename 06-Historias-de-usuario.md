
Este documento describe las **Historias de Usuario refinadas** correspondientes a los requisitos funcionales (RF‑1 a RF‑5) del sistema, junto con su desglose en **issues de GitHub** pensados para un tablero Kanban. 

El stack tecnológico es:

- **Frontend:** Angular + Bootstrap  
- **Backend:** Django REST Framework (API REST)  
- **Base de datos:** MySQL  

---

## 1. RF‑1 – Registrar productos en stock

**Rol:** Encargado de Inventario  
**Historia de Usuario:**  
Como encargado de inventario, quiero registrar un nuevo producto (nombre, código de barras, categoría, laboratorio, precio, stock inicial, fecha de vencimiento) para que el inventario refleje todos los medicamentos/insumos disponibles en la farmacia.

**Criterios de aceptación (Kanban):**  
- El usuario puede registrar un producto completo (todos los campos) mediante formulario en el frontend.  
- El sistema valida que el código de barras sea único y que los campos obligatorios no estén vacíos.  
- El producto se guarda correctamente y aparece en la lista de inventario ordenada por nombre y categoría.  
- El tiempo de respuesta para la creación y la carga del listado no supera 2 segundos (RNF‑1).

### Issue GitHub asociado: RF‑1 – Registrar productos en stock (CRUD Producto)

```markdown
**Título:** RF‑1 – Registrar productos en stock (nombre, código de barras, categoría, laboratorio, precio, stock inicial, fecha de vencimiento)

**Descripción:**  
Implementar el CRUD completo de productos en el sistema `InventarioFarmaStock‑2026` usando:
- Backend: Django + DRF (API REST)
- Frontend: Angular + Bootstrap
- Base de datos: MySQL

El usuario debe poder registrar nuevos productos, editarlos y verlos listados en una tabla con filtros básicos.

**Subtareas (checkout list):**

- [] DB / Django: Crear modelo `Producto` con campos: nombre, codigo_barras (unique), categoria, laboratorio, precio_compra, precio_venta, stock_actual, fecha_vencimiento.
- [] DB / Django: Configurar índices en `nombre` y `categoria`, y agregar validaciones inherentes al modelo.
- [] API / DRF: Crear `ProductoSerializer` con todos los campos y validación de campos obligatorios.
- [] API / DRF: Implementar `ProductoViewSet` con `list` y `create` y exponer endpoints: `GET /api/productos/` y `POST /api/productos/`.
- [] API / DRF: Asegurar que el código de barras sea único y que los error `400` contengan mensajes claros.
- [] Frontend / Angular: Crear módulo `InventarioModule` y componente `ProductosListComponent` que consume `GET /api/productos/`.
- [] Frontend / Angular: Crear componente `ProductoFormComponent` con formulario Bootstrap para crear/actualizar producto.
- [] Frontend / Angular: Mostrar mensajes de error en el frontend si el backend devuelve validation errors (código duplicado, campos vacíos, etc.).
- [] Pruebas: Verificar que el tiempo de respuesta en la creación y listado de productos no supere 2 segundos (RNF‑1).
```

---

## 2. RF‑2 – Gestionar entradas y salidas de stock

**Rol:** Encargado de Inventario  
**Historia de Usuario:**  
Como encargado de inventario, quiero registrar entradas y salidas de stock y ver el historial de movimientos para que quede trazabilidad completa de quién y cuándo modificó el inventario.

**Criterios de aceptación (Kanban):**  
- El usuario puede registrar una entrada (compra/devolución) y una salida (venta/baja) con fecha, cantidad y motivo.  
- Cada movimiento incrementa o decrementa el stock del producto y se guarda en un historial asociado al producto.  
- El historial muestra fecha, tipo de movimiento, cantidad, usuario responsable y motivo.  
- El tiempo de respuesta para registrar un movimiento y cargar el historial no supera 2 segundos (RNF‑1).

### Issue GitHub asociado: RF‑2 – Gestionar entradas y salidas de stock

```markdown
**Título:** RF‑2 – Gestionar entradas y salidas de stock, actualizando historial de movimientos

**Descripción:**  
Permitir registrar movimientos de stock (entradas y salidas) y mantener un historial por producto. El sistema debe reflejar el stock actualizado y mostrar el historial de movimientos en el frontend.

**Subtareas (checkout list):**

- [] DB / Django: Crear modelo `MovimientoStock` con campos: producto (FK), tipo (choices: entrada/salida), cantidad, fecha, motivo, usuario (FK a User).
- [] DB / Django: Hacer `migrate` y ajustar índices en `producto` y `fecha`.
- [] API / DRF: Crear `MovimientoStockSerializer` con validación para no permitir salidas cuando el stock actual sea insuficiente.
- [] API / DRF: Implementar vista `POST /api/movimientos/` que actualice `stock_actual` del producto asociado.
- [] API / DRF: Implementar `GET /api/movimientos/?producto_id=...` para listar movimientos de un producto.
- [] Frontend / Angular: Crear componente `MovimientoFormComponent` con formulario para registrar entrada/salida (tipo, cantidad, motivo, producto).
- [] Frontend / Angular: Crear componente `HistorialMovimientosComponent` que muestre tabla Bootstrap de movimientos por producto.
- [] Frontend / Angular: Validar en el frontend que no se envíe una salida si el stock mostrado es menor a la cantidad ingresada.
- [] Pruebas: Verificar que el tiempo de respuesta de la creación de movimientos y la carga de historial no supere 2 segundos (RNF‑1).
```

---

## 3. RF‑3 – Consultar y filtrar inventario

**Rol:** Farmacéutico o Encargado de Inventario  
**Historia de Usuario:**  
Como farmacéutico, quiero consultar y filtrar el inventario por nombre, código, categoría o lote para poder localizar rápidamente un producto sin recorrer toda la lista.

**Criterios de aceptación (Kanban):**  
- El usuario puede filtrar por nombre, código de barras, categoría y (si aplica) lote.  
- La búsqueda y los filtros son dinámicos y se aplican sin recargar la página.  
- Si no hay coincidencias, el sistema muestra un mensaje amigable indicando que no se encontraron productos.  
- El tiempo de respuesta de la búsqueda o filtro no supera 2 segundos (RNF‑1).

### Issue GitHub asociado: RF‑3 – Consultar y filtrar inventario

```markdown
**Título:** RF‑3 – Consultar y filtrar inventario por nombre, código, categoría o lote

**Descripción:**  
Implementar búsqueda y filtros en el listado de productos (nombre, código de barras, categoría, lote) usando API REST y tabla Angular con Bootstrap. El tiempo de respuesta debe ser rápido (≤ 2 s).

**Subtareas (checkout list):**

- [] DB / Django: Asegurar que `Producto` tenga índices en `nombre`, `codigo_barras`, `categoria` y (si aplica) `lote`.
- [] API / DRF: Implementar `GET /api/productos/?search=...&categoria=...&lote=...` usando `django_filters` o `Q objects`.
- [] API / DRF: Agregar paginación y ordenamiento por nombre y categoría.
- [] Frontend / Angular: En `ProductosListComponent`, agregar input de búsqueda (form‑control Bootstrap) que llame `GET /api/productos/?search=...` al escribir (sin recargar).
- [] Frontend / Angular: Agregar dropdown para filtrar por categoría y, si se usa, otro por lote.
- [] Frontend / Angular: Mostrar mensaje “No se encontraron productos” si la API devuelve lista vacía.
- [] Pruebas: Verificar que filtros y búsqueda no superen 2 segundos incluso con inventario grande (RNF‑1).
```

---

## 4. RF‑4 – Alertas de stock bajo

**Rol:** Administrador o Encargado de Inventario  
**Historia de Usuario:**  
Como administrador, quiero recibir alertas cuando el stock de un producto cae por debajo del mínimo definido para poder planificar compras y evitar faltantes de productos críticos.

**Criterios de aceptación (Kanban):**  
- El sistema permite definir un `stock_minimo` por producto en la configuración.  
- Cuando un movimiento de salida deja el stock por debajo del mínimo, el producto se marca como “stock bajo”.  
- El usuario puede ver una lista o filtro de productos con stock bajo.  
- Las alertas se actualizan en tiempo real tras cada movimiento de salida (RF‑2).

### Issue GitHub asociado: RF‑4 – Generar alertas de stock bajo

```markdown
**Título:** RF‑4 – Generar alertas de stock bajo cuando un producto cae por debajo del mínimo definido

**Descripción:**  
Marcar productos como “stock bajo” cuando el stock actual es menor al `stock_minimo` definido, y mostrar esa alerta en el listado de inventario.

**Subtareas (checkout list):**

- [] DB / Django: Agregar campo `stock_minimo` al modelo `Producto`.
- [] DB / Django: (Opcional) Agregar campo calculado o método `es_stock_bajo()` para facilitar consultas.
- [] API / DRF: Agregar lógica al `ProductoSerializer` para incluir `stock_bajo: true/false` según el cálculo.
- [] API / DRF: Implementar `GET /api/productos/?stock_bajo=true` para listar solo productos con stock bajo.
- [] Frontend / Angular: En la tabla de productos, agregar columna o badge Bootstrap que muestre “Stock bajo” si el flag es `true`.
- [] Frontend / Angular: Agregar botón/filtro “Mostrar solo stock bajo” que usa el endpoint `?stock_bajo=true`.
- [] Pruebas: Verificar que tras una salida que deja el stock por debajo del mínimo, el producto se marca correctamente como stock bajo.
```

---

## 5. RF‑5 – Reportes de stock y movimientos

**Rol:** Administrador o Encargado de Compras  
**Historia de Usuario:**  
Como administrador, quiero generar reportes de stock y movimientos por fecha, categoría o proveedor para analizar el rendimiento del inventario y justificar decisiones de compra.

**Criterios de aceptación (Kanban):**  
- El usuario puede seleccionar un rango de fechas y filtrar por categoría o proveedor.  
- El reporte muestra información agregada (cantidades ingresadas/vendidas, stock inicial/final, etc.).  
- El reporte puede visualizarse en pantalla y exportarse en PDF o CSV.  
- El tiempo de generación del reporte no supera 2 segundos para rangos típicos (RNF‑1).

### Issue GitHub asociado: RF‑5 – Generar reportes de stock y movimientos

```markdown
**Título:** RF‑5 – Generar reportes de stock y movimientos por fecha, categoría o proveedor

**Descripción:**  
Crear reportes de stock y movimientos filtrables por rango de fechas, categoría o proveedor, con exportación en PDF y/o CSV.

**Subtareas (checkout list):**

- [] DB / Django: Asegurar que `MovimientoStock` tenga índices en `fecha`, `categoria` y `proveedor` (si ya existe el modelo `Proveedor`).
- [] API / DRF: Crear serializador `ReporteStockSerializer` o `ReporteMovimientosSerializer`.
- [] API / DRF: Implementar `GET /api/reportes/stock/?start_date=...&end_date=...&categoria=...&proveedor=...` con agregaciones (SUM, GROUP BY).
- [] Frontend / Angular: Crear componente `ReporteStockComponent` con formulario Bootstrap (rango de fechas, categoría, proveedor).
- [] Frontend / Angular: Mostrar resultado en tabla Bootstrap y botón “Exportar PDF” / “Exportar CSV”.
- [] Backend / Export: Implementar exportación PDF (usando `WeasyPrint` o similar) o CSV (usando `django‑rest‑framework‑csv` o `tablib`).
- [] Pruebas: Verificar que el tiempo de generación del reporte no supere 2 segundos para rangos típicos (RNF‑1).
```