## 1. Historia de Usuario – RF‑1: Navegación SPA y vistas principales

**Como:** un Usuario final  
**Quiero:** navegar por la SPA usando un sistema de ruteo centralizado  
**Para que:** pueda acceder a HOME, Dashboard y “Quiénes Somos” sin recargar la página.

### Criterios de aceptación

- Existe un `AppRoutingModule` en Angular con rutas definidas: `/home`, `/dashboard`, `/quienes-somos`.  
- La página se carga como SPA; al cambiar de ruta no recarga el navegador.  
- Desde la barra de navegación se puede acceder a HOME, Dashboard y Quiénes Somos.  
- Cada ruta renderiza su componente (`HomeComponent`, `DashboardComponent`, `QuienesSomosComponent`).

### Tareas para el tablero Kanban 

- [] Crear módulo `AppRoutingModule` y configurar rutas: `/home`, `/dashboard`, `/quienes-somos`.  
- [] Crear componente `HomeComponent` con contenido orientado a la presentación del sistema.  
- [] Crear componente `DashboardComponent` con estructura básica de contenedor y espacios para futuras historias.  
- [] Crear componente `QuienesSomosComponent` con información de identidad, misión y propósito del proyecto.  
- [] Implementar `app-barra-navegacion` (Navbar) con enlaces a las tres rutas.  
- [] Verificar que el comportamiento sea SPA (no hay recarga de página al cambiar de vista).

---

## 2. Historia de Usuario – RF‑2: Acceso a historias de usuario desde el Dashboard

**Como:** un Usuario autenticado  
**Quiero:** acceder a al menos dos historias de usuario desde el Dashboard  
**Para que:** pueda interactuar con las funciones clave del sistema (inventario, movimientos, etc.).

### Criterios de aceptación

- El Dashboard muestra al menos dos secciones/links a historias de usuario (ej. “Gestión de inventario” y “Movimientos de stock”).  
- Al hacer clic en una de esas secciones, se navega a la vista de esa historia (por ejemplo, `InventarioComponent` y `MovimientosComponent`).  
- Las vistas de las historias de usuario se muestran correctamente y están conectadas al router.  

### Tareas para el tablero Kanban 

- [] Definir mínimamente 2 historias de usuario a implementar en frontend (ej. alta de productos, consulta de inventario).  
- [] Crear vista `InventarioComponent` y enlazarla con ruta `/dashboard/inventario`.  
- [] Crear vista `MovimientosComponent` y enlazarla con ruta `/dashboard/movimientos`.  
- [] Agregar dos cards o botones en `DashboardComponent` que redirijan a `/dashboard/inventario` y `/dashboard/movimientos`.  
- [] Verificar que el usuario pueda navegar entre Dashboard e historias sin recargar la página.  

---

## 3. Historia de Usuario – RF‑3: Registro de producto desde formulario reactivo

**Como:** un Encargado de Inventario  
**Quiero:** registrar un nuevo producto usando un formulario reactivo en Angular  
**Para que:** el sistema persista el producto en la base de datos vía API REST.

### Criterios de aceptación

- Existe un `FormularioProductoComponent` con un formulario reactivo controlado por `FormGroup` y `FormBuilder`.  
- El formulario incluye campos mínimos: nombre, código de barras, categoría, precio, stock inicial.  
- Se aplican validaciones: requeridos, longitud mínima/máxima, y formato de código de barras si corresponde.  
- Al enviar el formulario, la aplicación llama al endpoint `POST /api/productos/` (Django DRF).  
- Según la respuesta (201 OK, 400 Validation Error), se muestra un mensaje claro en la UI.  

### Tareas para el tablero Kanban

- [] Crear `ProductoService` en Angular para consumo de la API (`POST /api/productos/`).  
- [] Crear `FormularioProductoComponent` con `FormGroup` y `FormBuilder`.  
- [] Definir controles en el formulario: `nombre`, `codigo_barras`, `categoria`, `precio_compra`, `stock_actual`.  
- [] Aplicar validaciones: `required`, `minLength`, `maxLength` y `pattern` según el caso.  
- [] Vincular el botón de envío al método que hace `POST` al backend.  
- [] Mostrar mensaje de éxito o error según el código de estado (201, 400).  

---

## 4. Historia de Usuario – RNF‑1: Arquitectura modular y componentes reutilizables

**Como:** un Desarrollador Frontend  
**Quiero:** estructurar el proyecto Angular con carpetas y componentes modulares  
**Para que:** el código sea escalable, mantenible y reutilizable en futuras épocas del proyecto.

### Criterios de aceptación

- Existe una estructura de carpetas clara: `app/`, `app/shared/`, `app/components/`, `app/features/`, `app/services/`.  
- Hay componentes reutilizables en `shared/` (navbar, formularios base, modales, etc.).  
- Cada feature (ej. inventario, movimientos) tiene su propio módulo dentro de `app/features/`.  
- Los servicios de API se encuentran en `app/services/` y se inyectan en los componentes adecuadamente.  

### Tareas para el tablero Kanban 

- [] Definir estructura de carpetas: `app/components/`, `app/shared/`, `app/features/`, `app/services/`.  
- [] Crear `shared/` con al menos dos componentes reutilizables: `NavbarComponent` y `FormularioBaseComponent` (opcional).  
- [] Crear `features/inventario/` con su módulo y componentes (`InventarioListComponent`, `FormularioProductoComponent`).  
- [] Crear `features/movimientos/` con `MovimientosListComponent` y `FormularioMovimientoComponent` (base).  
- [] Crear `services/producto.service.ts` y `services/movimiento.service.ts`.  
- [] Verificar que los componentes importen correctamente de sus módulos y servicios.  

---

## 5. Historia de Usuario – RNF‑2: Rendimiento, UI/UX y formulario con buenas prácticas

**Como:** un Usuario final  
**Quiero:** que la aplicación responda rápido y se vea limpia y coherente  
**Para que:** la experiencia de usuario sea fluida y profesional, y el código siga buenas prácticas.

### Criterios de aceptación

- Las vistas principales (HOME, Dashboard, formulario de producto) se cargan en un tiempo razonable (sin bloqueos excesivos en la UI).  
- El diseño utiliza Bootstrap de forma consistente (alineación, márgenes, colores, tamaño de texto).  
- El formulario reactivo usa `[(ngModel)]` o `formControlName` sin hardcoding en el HTML.  
- El HTML es semántico: uso de `<section>`, `<article>`, `<nav>`, etc., donde corresponde.  
- No hay errores de consola JavaScript ni peticiones que se repitan innecesariamente.  

### Tareas para el tablero Kanban 

- [] Revisar y simplificar el flujo de datos en el `DashboardComponent` para evitar operaciones pesadas en el template.  
- [] Aplicar estilos de Bootstrap a todas las vistas principales (HOME, Dashboard, FormularioProducto).  
- [] Asegurar que el formulario reactivo utilice `formControlName` y `formGroup` en lugar de `ngModel` if possible.  
- [] Revisar HTML y reemplazar divs genéricos por elementos semánticos donde aplique.  
- [] Agregar `indicators de carga` (ej. spinner sencillo) en operaciones de API para mejorar percepción de rendimiento.  
- [] Probar en al menos dos tamaños de pantalla (desktop y móvil) y ajustar el diseño con Bootstrap.  