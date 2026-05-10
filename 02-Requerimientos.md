## Requisitos funcionales (RF)

### RF‑1 – Navegación y vistas principales en la SPA

**Descripción:**  
La aplicación debe permitir al usuario navegar entre las vistas principales de la SPA con un sistema de ruteo centralizado en Angular, sin recargar la página, y mostrar las siguientes secciones:

- **HOME (Landing Page):** página de inicio orientada a la presentación del sistema y a la experiencia del usuario.  
- **Dashboard (según rol):** vista personalizada que responda a las historias de usuario implementadas, mostrando opciones adaptadas al perfil del usuario autenticado (sin control de seguridad detallado en esta etapa).  
- **Quiénes Somos:** sección informativa que comunica la identidad, misión y propósito del proyecto o la organización.

### RF‑2 – Gestión de historias de usuario clave desde el Dashboard

**Descripción:**  
Desde el Dashboard del usuario, la aplicación debe permitir al usuario:

- Acceder a **al menos dos historias de usuario** del sistema `InventarioFarmaStock‑2026` (por ejemplo: alta de productos, gestión de movimientos de stock, consulta de inventario).  
- Visualizar información relevante asociada a esas historias (listas de productos, movimientos, estadísticas básicas).  
- Navegar entre las vistas de esas historias usando el router de Angular, manteniendo un flujo de usuario coherente.

---

### RF‑3 – Interacción con el backend vía API REST

**Descripción:**  
El frontend Angular debe comunicarse con el backend (Django + DRF) mediante una **API REST** para:

- Consumir datos de productos, movimientos, reportes y otras entidades modeladas.  
- Enviar datos a través de **al menos un formulario reactivo** (por ejemplo, alta de producto o registro de entrada/salida de stock) que se mapee a un endpoint `POST` del backend.  
- Mostrar en la interfaz la respuesta del backend (mensaje de éxito, errores de validación, código de estado) de forma clara y sin bloquear la navegación.


## Requisitos no funcionales (RNF)

### RNF‑1 – Arquitectura modular y mantenible en Angular

**Descripción:**  
La aplicación Angular debe cumplir con:

- Estructura de carpetas **modular** (por ejemplo: `shared/`, `components/`, `features/`, `services/`) que permita escalabilidad y mantenibilidad del código.  
- Componentes **reutilizables** (por ejemplo: `HeaderComponent`, `SidebarComponent`, `FormularioProductoComponent`) agrupados según el material de estudio.  
- Separación clara entre **servicios** (comunicación con la API) y **componentes** (vista y lógica de presentación), siguiendo buenas prácticas de arquitectura Angular.

---

### RNF‑2 – Rendimiento y buenas prácticas de UI/UX

**Descripción:**  
La aplicación debe:

- Responder con tiempos de carga razonables en las vistas principales (HOME, Dashboard, formulario de historias de usuario), priorizando precarga de datos esenciales y gestión eficiente de la API.  
- Aplicar **buenas prácticas de HTML y CSS** (semántica, accesibilidad básica, adaptabilidad en pantalla, uso coherente de Bootstrap).  
- Asegurar que el **formulario reactivo** cumpla con validaciones (campos requeridos, longitud mínima/máxima, formatos de email/teléfono si corresponde) y que el DOM se actualice mediante data binding sin hardcoding en el HTML.

