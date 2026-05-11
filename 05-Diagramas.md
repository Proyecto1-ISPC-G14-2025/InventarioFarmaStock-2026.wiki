## Diagramas
<img width="786" height="621" alt="DER_conceptual_farmastock" src="https://github.com/user-attachments/assets/9c8c23df-e882-40af-8aa8-7df24ee1b2a1" />

***

<img width="962" height="592" alt="DER_farmastock" src="https://github.com/user-attachments/assets/f1337442-298a-41d4-b6f3-9e9c3b117a7b" />

## Modelo Relacional

| Tabla | Campos |
|-------|--------|
| **PROVEEDOR** | `id` PK, `nombre`, `contacto`, `telefono`, `email` |
| **MEDICAMENTO** | `id` PK, `nombre`, `codigo_barras`, `categoria`, `lote`, `stock_actual`, `stock_minimo`, `precio_compra`, `fecha_expiracion`, `proveedor_id` FK |
| **USUARIO** | `id` PK, `nombre`, `email`, `password_hash`, `rol`, `activo` |
| **MOVIMIENTO** | `id` PK, `tipo`, `cantidad`, `fecha`, `motivo`, `medicamento_id` FK, `usuario_id` FK |

### Relaciones
- **PROVEEDOR** 1 → N **MEDICAMENTO** (`proveedor_id`)
- **MEDICAMENTO** 1 → N **MOVIMIENTO** (`medicamento_id`)
- **USUARIO** 1 → N **MOVIMIENTO** (`usuario_id`)