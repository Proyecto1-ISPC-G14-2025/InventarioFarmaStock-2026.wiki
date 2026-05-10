## Ceremonias

# 🏃‍♂️ **CEREMONIAS SCRUM - SPRINT 1** 
## **InventarioFarmaStock-2026**

**Sprint 1:** 07/05/2026 - 11/05/2026 (7 días)  
**Capacidad equipo:** 40 horas | **Velocity lograda:** 13/16 puntos (81%)  
**Sprint Goal:** "Implementar navegación SPA completa (Angular) y formulario reactivo de productos conectado a API Django"  
**Repositorio:** [InventarioFarmaStock-2026](https://github.com/Proyecto1-ISPC-G14-2025/InventarioFarmaStock-2026)

---

## 📋 **1. SPRINT PLANNING** 
**Fecha:** 04/05/2026 | **Duración:** 60 min | **Herramienta:** Mural + GitHub Projects

### **Participantes**
| Rol | Nombre | Responsabilidades |
|-----|--------|-------------------|
| Product Owner | Nicolas Calmucci | Priorización backlog |
| Scrum Master | Nicolas Calmucci | Facilitación reunión |
| Frontend | Nicolas Calmucci | Angular + Bootstrap |
| Backend | Nicolas Calmucci | Django + MySQL |

### **Sprint Goal definido**


### **Historias seleccionadas**

| ID | Historia | Prioridad | Story Points | Responsable |
|----|----------|-----------|--------------|-------------|
| US-01 | Navegación SPA completa | **Must** | 5 | Frontend |
| US-02 | Acceso usuario a Dashboard | **Must** | 3 | Frontend |
| US-03 | Formulario reactivo productos | **Must** | 8 | Fullstack |
| **Total** | | | **16 pts** | |

### **Sprint Backlog inicial (tareas desglosadas)**

US-01: Navegación SPA [5pts]
├── 1.1 AppRoutingModule + 3 rutas principales [2pts]
├── 1.2 HomeComponent + template Bootstrap [1pt]
├── 1.3 DashboardComponent base [1pt]
└── 1.4 NavbarComponent reutilizable [1pt]

US-02: Dashboard con accesos [3pts]
├── 2.1 InventarioComponent + ruta /dashboard/inventario [1pt]
├── 2.2 MovimientosComponent + ruta [1pt]
└── 2.3 Cards navegables en Dashboard [1pt]

US-03: Formulario productos [8pts]
├── 3.1 Backend: Producto model + API DRF [2pts]
├── 3.2 ProductoService Angular (POST) [2pts]
├── 3.3 Formulario reactivo + validaciones [3pts]
└── 3.4 Mensajes éxito/error UI [1pt]


**Decisión:** Capacidad OK (16/40 horas disponibles)

---

## 📅 **2. DAILY SCRUMS** 
**(08/05 - 12/05 | 09:00 | 15 min diarios)**

### **Formato Daily (GitHub Projects)**

¿Qué hice AYER? → Mover tarjetas DONE

¿Qué haré HOY? → Mover a DOING

¿Impedimentos? → Parking Lot



### **Daily #1 (08/05)**
| Miembro | Ayer | Hoy | Impedimentos |
|---------|------|-----|-------------|
| Nicolas | - | 1.1 AppRoutingModule | Ninguno |
| Frontend | - | 1.2 HomeComponent | Angular CLI |
| Backend | Django init | 3.1 Producto model | CORS pendiente |

**Parking Lot:** "Definir environment.ts URL base API"

### **Daily #2 (09/05)**

✅ DONE: 1.1, 1.2, 3.1
🔄 DOING: 1.3, 1.4, 3.2
📋 TO-DO: US-02 completa, 3.3, 3.4


### **Daily #3 (10/05) - Estado Final**

✅ US-01: 100% DONE (navegación SPA OK)
✅ US-03: 75% (API + service listos)
🟡 US-02: 50% (1/3 cards)


---

## 🎬 **3. SPRINT REVIEW** 
**Fecha:** 13/05/2026 | **Hora:** 16:00 | **Duración:** 45 min

### **✅ Incremento entregado (Definition of Done)**

| Historia | Estado | Evidencia |
|----------|--------|-----------|
| **US-01** | ✅ **DONE** | `/home` → `/dashboard` → `/quienes-somos` sin recarga |
| **US-03** | ✅ **DONE** | Formulario → POST /api/productos/ → "Producto creado" |
| **US-02** | 🟡 **80%** | Dashboard con 2/3 cards navegables |

### **Demo realizado**


✅ Navbar: HOME | DASHBOARD | QUIÉNES SOMOS

✅ Formulario: [Nombre][Código][Precio] → Submit → "¡Éxito!"

✅ API Django: Status 201 Created

🟡 Dashboard: 2 cards OK, 1 pendiente
---

## 🔄 **4. SPRINT RETROSPECTIVA** 
**Fecha:** 13/05/2026 | **Hora:** 17:00 | **Duración:** 45 min | **Formato:** Barco

### **⚓️ ANCLA - ¿Qué fue genial?** 🟢

1. **Navegación completada día 4** (anticipado)
2. **Pair programming formulario** (efectivo)
3. **Daily precisas** (15min exactos)
4. **GitHub Projects realtime**
5. **Mural template útil**

### **🌊 AGUA - ¿Qué mantener?** 🔵

1. Dailies 09:00
2. Tareas <4hs
3. Demo+capturas wiki
4. Planning detallado

### **🦈 TIBURÓN - ¿Qué atacó?** 🔴

1. **US-02 subestimada** (3→5pts)
2. **CORS Angular/Django** (4hs)
3. **Dependencias circulares** Angular
4. **Definition of Done** ambigua

### **💨 VIENTO - ¿Qué ayudó?** 🟡

1. Plantillas historias predefinidas
2. RF/RNF documentados
3. Stack conocido
4. Wiki estructurada

### **✅ ACCIONES CONCRETAS SPRINT 2**

| # | Acción | Responsable | Fecha |
|---|--------|-------------|-------|
| 1 | **Definir DoD** por historia | Scrum Master | 14/05 |
| 2 | **Preconfigurar CORS** | Backend | 14/05 |
| 3 | **Refinar estimaciones** US-02 | Equipo | Planning |
| 4 | **Checklist técnico** tareas | QA | Cada historia |

---




