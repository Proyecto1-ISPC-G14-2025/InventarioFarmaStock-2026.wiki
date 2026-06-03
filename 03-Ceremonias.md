## Ceremonias

# 🏃‍♂️ **CEREMONIAS SCRUM - SPRINT 1** 
## **InventarioFarmaStock-2026**

**Sprint 1:** 07/05/2026 - 11/05/2026 (7 días)  
**Capacidad equipo:** 40 horas | **Velocity lograda:** 13/16 puntos (81%)  
**Sprint Goal:** "Implementar navegación SPA completa (Angular) y CRUD conectado a API Django"  
**Repositorio:** [InventarioFarmaStock-2026](https://github.com/Proyecto1-ISPC-G14-2025/InventarioFarmaStock-2026)

---

## 📋 **1. SPRINT PLANNING** 
**Fecha:** 07/05/2026 | **Duración:** 60 min | **Herramienta:** GitHub Projects

### **Participantes**
| Rol | Nombre | Responsabilidades |
|-----|--------|-------------------|
| Product Owner | Nicolas Calmucci | Priorización backlog |
| Scrum Master | Nicolas Calmucci | Facilitación reunión |
| Frontend | Nicolas Calmucci - Cesar Ramiro Ruggieri - Kevin Agustin Astrada - Jorgelina Leonora Sap|Angular + Bootstrap |
| Backend | Nicolas Calmucci  Nicolas Calmucci - Cesar Ramiro Ruggieri - Kevin Agustin Astrada - Jorgelina Leonora Sapp| Django + MySQL |

### **Sprint Goal definido**


### **Historias seleccionadas**

| ID | Historia | Prioridad | Story Points | Responsable |
|----|----------|-----------|--------------|-------------|
| US-01 | Navegación SPA completa | **Must** | 5 | Frontend |
| US-02 | Acceso usuario a Dashboard | **Must** | 3 | Frontend |
| US-03 | Formularios reactivos  | **Must** | 8 | Fullstack |
| **Total** | | | **16 pts** | |



## 📅 **2. DAILY SCRUMS** 
**(08/05 - 11/05 | 09:00 | 15 min diarios)**

### **Formato Daily**

¿Qué hice AYER? → Mover tarjetas DONE

¿Qué haré HOY? → Mover a DOING

¿Impedimentos? → Parking Lot

### **Daily #1 (08/05)**
| Miembro | Ayer | Hoy | Impedimentos |
|---------|------|-----|-------------|
| Frontend | - | 1.1 AppRoutingModule | Ninguno |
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
**Fecha:** 11/05/2026 | **Hora:** 16:00 | **Duración:** 45 min

### **✅ Incremento entregado (Definition of Done)**

| Historia | Estado | Evidencia |
|----------|--------|-----------|
| **US-01** | ✅ **DONE** | `/home` → `/dashboard` → `/quienes-somos` sin recarga |
| **US-03** | ✅ **DONE** | Formulario Reactivo → Login y Contacto |
| **US-02** | 🟡 **80%** | Dashboard con 2/3 cards navegables |

### **Demo realizado**


✅ Navbar: HOME | DASHBOARD | QUIÉNES SOMOS

✅ Formulario: [Nombre][telefono][Mensaje] → Submit → "¡Éxito!" //  Formulario: [email][clave] → Submit → "¡Éxito!"

✅ API Django: Status 201 Created

---

## 🔄 **4. SPRINT RETROSPECTIVA** 
**Fecha:** 11/05/2026 | **Hora:** 17:00 | **Duración:** 45 min | **Formato:** Barco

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
# 🏃‍♂️ CEREMONIAS SCRUM - SPRINT 2

**InventarioFarmaStock-2026**

**Sprint 2:** 14/05/2026 - 28/05/2026 (14 días)

**Capacidad equipo:** 80 horas | **Velocity lograda:** 26/30 puntos (87%)

**Sprint Goal:** *"Implementar integración completa Angular 21 + Django REST Framework mediante APIs REST, autenticación, formularios reactivos y CRUD funcional con persistencia en base de datos"*

**Repositorio:** InventarioFarmaStock-2026

---

# 📋 1. SPRINT PLANNING

**Fecha:** 14/05/2026 | **Duración:** 60 min | **Herramienta:** GitHub Projects

## Participantes

| Rol | Nombre | Responsabilidades |
|------|---------|------------------|
| Product Owner | Nicolas Calmucci | Priorización backlog |
| Scrum Master | Nicolas Calmucci | Facilitación reunión |
| Frontend | Nicolas Calmucci - Cesar Ramiro Ruggieri - Kevin Agustin Astrada - Jorgelina Leonora Sapp | Angular 21 + Bootstrap |
| Backend | Nicolas Calmucci - Cesar Ramiro Ruggieri - Kevin Agustin Astrada - Jorgelina Leonora Sapp | Django REST Framework + MySQL |

## Sprint Goal definido

### Historias seleccionadas

| ID | Historia | Prioridad | Story Points | Responsable |
|----|-----------|-----------|-------------|-------------|
| US-04 | Consumo de API REST desde Angular | Must | 5 | Frontend |
| US-05 | CRUD completo de Productos | Must | 8 | Fullstack |
| US-06 | CRUD completo de Usuarios | Must | 8 | Fullstack |
| US-07 | Sistema de autenticación básica | Must | 5 | Backend |
| US-08 | Validaciones y manejo de errores | Should | 4 | Fullstack |
| **Total** |  |  | **30 pts** | |

---

# 📅 2. DAILY SCRUMS

*(15/05 - 28/05 | 09:00 | 15 min diarios)*

## Formato Daily

**¿Qué hice AYER?** → Mover tarjetas DONE

**¿Qué haré HOY?** → Mover a DOING

**¿Impedimentos?** → Parking Lot

---

## Daily #1 (15/05)

| Miembro | Ayer | Hoy | Impedimentos |
|----------|------|------|--------------|
| Frontend | - | Configurar HttpClient y Services | Ninguno |
| Frontend | - | Routing avanzado Angular | Ninguno |
| Backend | API base | Crear Serializers y ViewSets | CORS pendiente |

**Parking Lot:** "Definir estructura estándar de respuestas JSON"

---

## Daily #2 (18/05)

✅ DONE: Configuración Angular 21

✅ DONE: HttpClient integrado

🔄 DOING: CRUD Productos

📋 TO-DO: CRUD Usuarios, Login, Validaciones

---

## Daily #3 (21/05)

✅ DONE: Endpoints REST Productos

✅ DONE: Integración Angular ↔ Django

🔄 DOING: Formularios Reactivos

📋 TO-DO: Autenticación y permisos

---

## Daily #4 (25/05)

✅ DONE: CRUD Productos completo

✅ DONE: CRUD Usuarios completo

🔄 DOING: Validaciones personalizadas

📋 TO-DO: Evidencias y documentación técnica

---

## Daily #5 (28/05) - Estado Final

✅ US-04: 100% DONE (Consumo API funcional)

✅ US-05: 100% DONE (CRUD Productos operativo)

✅ US-06: 100% DONE (CRUD Usuarios operativo)

✅ US-07: 100% DONE (Autenticación básica implementada)

🟡 US-08: 75% (Validaciones avanzadas pendientes)

---

# 🎬 3. SPRINT REVIEW

**Fecha:** 28/05/2026 | **Hora:** 16:00 | **Duración:** 45 min

## ✅ Incremento entregado (Definition of Done)

| Historia | Estado | Evidencia |
|-----------|---------|-----------|
| US-04 | ✅ DONE | Angular consume API REST correctamente |
| US-05 | ✅ DONE | CRUD Productos funcionando |
| US-06 | ✅ DONE | CRUD Usuarios funcionando |
| US-07 | ✅ DONE | Login y autenticación básica operativa |
| US-08 | 🟡 75% | Validaciones implementadas parcialmente |

## Demo realizado

✅ Angular 21 conectado a Django REST Framework

✅ Navegación mediante Routing avanzado

✅ Formularios Reactivos funcionando

✅ CRUD Productos (Create - Read - Update - Delete)

✅ CRUD Usuarios (Create - Read - Update - Delete)

✅ Persistencia correcta en MySQL

✅ Consumo API mediante HttpClient y RxJS

✅ Gestión básica de errores HTTP

✅ Sistema de autenticación funcional

---

# 🔄 4. SPRINT RETROSPECTIVA

**Fecha:** 28/05/2026 | **Hora:** 17:00 | **Duración:** 45 min | **Formato:** Barco

## ⚓️ ANCLA - ¿Qué fue genial? 🟢

- Integración Angular-Django completada exitosamente.
- CRUD funcional sobre entidades principales.
- Arquitectura modular mantenida durante todo el sprint.
- Comunicación estable mediante APIs REST.
- Documentación técnica actualizada continuamente.

## 🌊 AGUA - ¿Qué mantener? 🔵

- Dailies 09:00.
- GitHub Projects para seguimiento.
- Commits frecuentes.
- Uso de componentes reutilizables.
- Documentación en Wiki paralela al desarrollo.

## 🦈 TIBURÓN - ¿Qué atacó? 🔴

- Configuración inicial de CORS.
- Validaciones duplicadas Frontend/Backend.
- Autenticación requirió más tiempo del estimado.
- Algunos errores de serialización en API.
- Documentación técnica consumió más tiempo del previsto.

## 💨 VIENTO - ¿Qué ayudó? 🟡

- Uso de Django REST Framework.
- HttpClient y RxJS.
- Bootstrap para diseño responsive.
- Arquitectura modular definida desde Sprint 1.
- Historias de Usuario previamente refinadas.

---

# ✅ ACCIONES CONCRETAS SPRINT 3

| # | Acción | Responsable | Fecha |
|---|---------|-------------|--------|
| 1 | Implementar pruebas unitarias Angular | Frontend | Sprint 3 |
| 2 | Incorporar pruebas de API REST | Backend | Sprint 3 |
| 3 | Mejorar sistema de permisos y seguridad | Fullstack | Sprint 3 |
| 4 | Completar validaciones avanzadas | Equipo | Sprint 3 |
| 5 | Preparar documentación final ABP y Póster | Equipo | Sprint 3 |

---