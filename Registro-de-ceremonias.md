# LogistiCom

LogistiCom es un sistema de gestión para empresas que trabajan con **comisiones de paquetería**, permitiendo la visualización organizada de datos, administración diaria, trazabilidad de envíos y control financiero básico.

### Alcance del sistema
- Gestión de usuarios y conductores.
- Registro, modificación y eliminación de vehículos.
- Registro de viajes y cálculo de comisiones.
- Gestión de ingresos, egresos y carteras.
- Registro y consulta de mantenimientos de vehículos.
- Plataforma web y app multiplataforma para conductores.

El sistema consta de dos módulos principales:

1. **Web App – Administración:** Panel central para supervisión y gestión.
2. **App Multiplataforma – Conductores:** Registro de viajes y visualización de comisiones.

---

## Equipo de desarrollo
| Nombre | Rol |
|--------|-----|
| Tomás Agustín Huespe | Developer |
| Ángel Nicolás Rivero | Developer |
| Verónica Analía Gagliardi | Developer |
| Tobias Molina | Developer |
| Gonzalo Nicolás Quiroga | Product Owner/Developer |
| Lanfranco Darel Caballero | Scrum Master/Developer |

---
## Tecnologías
- Lenguajes/herramientas: Python, CSS, HTML, XAMPP, Docker
- Base de datos: MySQL  
- Control de versiones: GitHub  

---

# 🏁 Sprint 0 – Planificación

## 🎯 Objetivo del Sprint 0
Preparar la base del proyecto: documentación inicial, setup del repositorio, modelos y organización en GitHub (Kanban, Issues, Milestones).

---

## 📋 Product Backlog (referencia)
Las historias de usuario ya están definidas y cargadas como *issues*.  
Se organizarán en **milestones** según módulos:

- Sprint 0
- MVP Administración  
- Gestión de Mantenimiento  
- Finanzas  
- App Conductores – Viajes  
- App Conductores – Comisiones  

---

## ✅ Sprint Backlog – Sprint 0
Tareas acordadas por el equipo para este sprint:

### 1. Documentación inicial
- [ ] Redactar documento de requisitos IEEE 830  
- [ ] Escribir `README.md` con descripción, instalación y stack  

### 2. Modelado
- [ ] Crear **Diagrama de Clases UML** (versión inicial)  
- [ ] Definir **DER (Diagrama Entidad-Relación)** de la base de datos  

### 3. Organización en GitHub
- [ ] Configurar **Project Kanban** (columas: Backlog, To Do, In Progress, Done)  
- [ ] Cargar **issues** (ya disponibles)  
- [ ] Agrupar por **Milestones** (MVP Administración, Finanzas, etc.)  
- [ ] Asignar responsables iniciales  

---

## ✅ Sprint Backlog – Sprint 1 - Historias de Usuario

Las historias de usuario se encuentran documentadas en el siguiente archivo:

[Historias_de_Usuario_Sprint1.xlsx](https://github.com/user-attachments/files/22374514/Historias_de_Usuario_Sprint1.xlsx)

---

## Entregables de los Sprint's

| Ceremonia | Entregable |
|-----------|------------|
| Sprint Planning | Sprint Backlog registrado en Wiki, tareas asignadas a miembros del equipo |
| Daily Scrum | Registro breve diario de avances y bloqueos en Wiki o Kanban |
| Sprint Review | Video demostrativo (5-10 min) y descripción de logros subido a Wiki y foro |
| Sprint Retrospective | Registro de feedback, lecciones aprendidas y plan de mejoras en Wiki |

---

## 📝 Sprint 0 - Síntesis de la reunión
En la reunión de planificación del **Sprint 0**, el equipo definió como objetivo preparar la base documental y técnica del proyecto.  
Se acordó dividir el trabajo en cuatro bloques: **Documentación inicial, Modelado, Organización en GitHub y Configuración del tablero Kanban**.  

Cada miembro asumió una tarea específica para asegurar el cumplimiento del objetivo.  
El resultado esperado de Sprint 0 es contar con:  

- Documento de requisitos IEEE 830  
- `README.md` inicial  
- Diagramas de clases y DER  
- Tablero Kanban operativo con issues organizadas en milestones  

---

## 📝 Sprint 1 - Síntesis de la reunión

En la reunión de planificación del Sprint 1, el equipo decidió que el objetivo era arrancar con armar el frontend básico y meter la persistencia con base de datos en el programa consola (backend).

Se acordó dividir el trabajo en tres bloques principales:  
1. **Frontend**: desarrollo del sitio web navegable con al menos tres páginas (Landing/Home, Servicios/Productos con galería, y Contacto), aplicando estilos CSS y Bootstrap, asegurando diseño responsive.  
2. **Backend**: implementación de registro y login con diferenciación de roles (usuario y administrador), gestión básica de usuarios (visualización, edición, eliminación y asignación de roles) y ejecución desde consola.  
3. **Base de datos**: diseño lógico y físico de las entidades principales (*Usuarios*, *Roles*, *Comisiones*), generación del script SQL con las tablas y relaciones, y documentación con diagramas DER, relacional y de clases.  

Cada miembro del equipo asumió tareas específicas asociadas a los issues, los cuales fueron organizados dentro de la **milestone Sprint 1** y vinculados a las **historias de usuario**.  

El resultado esperado del Sprint 1 es contar con:  

- Sitio web funcional y responsive con navegación básica (Home, Servicios, Contacto).  
- Backend operativo por consola con registro, login y roles diferenciados.  
- Funcionalidades de usuario estándar y administrador implementadas.  
- Base de datos en MySQL con modelo relacional normalizado y script `database.sql` en el repositorio.  
- Documentación actualizada con diagramas (DER, relacional y de clases).  

---

## Video SPRINT 0 - Daily:

https://drive.google.com/file/d/1v9q63MRm3SBd90xPphJcDNpB3wvCRrLL/view?usp=sharing

## Video SPRINT 0 - Review (Revisión):

https://drive.google.com/file/d/1uJQ2LoecCYvSO6GUpc8BxTyT0-zZTa3a/view?usp=sharing

---


## 📝 Sprint 2 - Construcción Final del Proyecto Web  
***Periodo:*** Octubre 2025  
---

### Objetivos:

Consolidar el desarrollo full stack de **LogistiCom**, creando el frontend navegable, backend funcional, base de datos y documentación IEEE830.  
El objetivo principal fue lograr un sistema estable con documentación coherente y despliegue funcional.

---

### Sprint Planning  
**Fecha:** 10/10/2025  

### Acuerdos tomados
- Definir estructura del proyecto full stack (frontend + backend).  
- Tomás y Ángel: HTML/JS del frontend.  
- Verónica y Tobias: backend y base de datos.  
- Gonzalo y Lanfranco: documentación, tablero Kanban y control de versiones.  
- Se fijaron **fechas de revisión parcial** y **checklist de entregables**.  
- Vincular issues y tareas (US/TK) con milestone “Sprint 2”.

---

### Dailys

### **11/10/2025**
| Integrante | Avance | Bloqueos |
|-------------|---------|-----------|
| Tomás | Inicio del maquetado de Home y Contacto | Ninguno |
| Ángel | Diseño de estilos CSS y prueba con Bootstrap | Ninguno |
| Verónica | Configuración inicial de la base de datos MySQL | Ajuste de credenciales |
| Tobias | Scripts Python para login y registro | Errores en rutas SQL |
| Gonzalo | Revisión de WIKI y asignación de issues | Ninguno |
| Lanfranco | Coordinación de tareas y actualización de Kanban | Ninguno |

### **12/10/2025**
| Integrante | Avance | Bloqueos |
|-------------|---------|-----------|
| Tomás | Finalizó Home y Galería | Validación responsive |
| Ángel | Validaciones JS y favicon | Bug en evento onclick |
| Verónica | Creación de tablas Usuarios, Roles, Comisiones | Validar constraints |
| Tobias | CRUD de Usuarios y Comisiones | JOIN incorrecto |
| Gonzalo | Vinculación de tareas con US | Ninguno |
| Lanfranco | Seguimiento y revisión de commits | Ninguno |

---

### Sprint Review  

### **Demo presentada (13/10/2025)**
**Contenido:**  
- Navegación funcional entre Home, Galería y Contacto.  
- Validaciones JS en formularios de login y registro.  
- Ejemplo funcional de envío de correo desde `contacto.html`.  
- Backend con CRUD de comisiones y usuarios.  
- Scripts SQL actualizados con relaciones JOIN.  

**Video Review:**  
[Ver presentación (Google Drive)](https://drive.google.com/file/d/1examplelink/view?usp=sharing)

---

### Sprint Retrospective  

| Integrante | Evaluación / Aprendizaje | Mejora propuesta |
|-------------|--------------------------|------------------|
| Tomás | Cumplió los objetivos del frontend. | Mejorar estructuración del CSS modular. |
| Ángel | Avance sólido en validaciones JS. | Automatizar pruebas y optimizar DOM. |
| Verónica | Base de datos estable. | Revisar normalización. |
| Tobias | Backend funcional. | Documentar mejor los métodos Python. |
| Gonzalo | Coordinación efectiva. | Aumentar revisión de PR diarios. |
| Lanfranco | Kanban actualizado y claro. | Reuniones de seguimiento más breves. |

---

### Novedades del equipo  
- Se agregó **favicon** y se mejoró la semántica HTML.  
- **Validaciones JS** funcionales en login, registro y contacto.  
- Se integró un **ejemplo de envío de correo funcional** (simulado).  
- **Refactor del backend**: nuevos módulos `repositorio_comision.py` y `servicio_comision.py`.  
- **Documentación IEEE830** y **diagramas DER y de Clases** actualizados en PDF.  

---

### Documentación actualizada

| Documento | Enlace |
|------------|--------|
| IEEE 830 – Requerimientos | [Ver PDF](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/IEEE830.pdf) |
| Diseño y Documentación de Base de Datos | [Ver Markdown](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Dise%C3%B1o%20y%20Documentaci%C3%B3n%20de%20la%20Base%20de%20Datos.md) |
| Diagrama DER | [Ver PDF](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/DER.pdf) |
| Diagrama de Clases | [Ver PDF](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Clases.pdf) |
| Modelos de Casos de Uso | [Ver Markdown](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Modelos%20de%20Casos%20de%20uso.md) |

---

### Plantilla de Historias de Usuario – Sprint 2  

[Historias de Usuario - Sprint 2](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Modelos%20de%20Casos%20de%20uso.md)

### Entregables del Sprint 2
 
- Frontend desplegado en GitHub Pages:  
  🔗 [https://devcordoba.github.io/logisticom-2do-cuatrimestre/](https://devcordoba.github.io/logisticom-2do-cuatrimestre/)
- Backend funcional con scripts SQL.  
- Diagramas DER y de clases actualizados (PDF).  
- Documento IEEE830 actualizado.  
- Casos de uso documentados y enlazados.  
- Registro completo de planning, dailys, review y retrospective en Wiki.

---

**Sprint cerrado el:** 13/10/2025  
