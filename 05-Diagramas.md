## Diagramas
### Diagrama conceptual
<img width="786" height="621" alt="DiagramaConceptual" src="https://github.com/user-attachments/assets/495b86c5-581d-4f53-8521-0532d9253bbd" />

***
### Diagrama de Clases
<img width="704" height="691" alt="Diagrama De Clases (1)" src="https://github.com/user-attachments/assets/33baab3f-35fe-4d6c-bd80-667acf288e28" />

***
### DER Relacional
<img width="931" height="561" alt="DER_RELACIONAL" src="https://github.com/user-attachments/assets/e975c401-fef4-44f8-b7bb-63d85df543ef" />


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