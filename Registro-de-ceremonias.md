# LogistiCom

LogistiCom es un sistema de gestión para empresas que trabajan con **comisiones de paquetería**, permitiendo la visualización organizada de datos, administración diaria, trazabilidad de envíos y control financiero básico.

## Alcance del sistema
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
| Gonzalo Nicolás Quiroga | Product Owner / Developer |
| Lanfranco Darel Caballero | Scrum Master / Developer |

---

## Tecnologías
- Lenguajes y herramientas: Python, CSS, HTML, XAMPP, Docker  
- Base de datos: MySQL  
- Control de versiones: GitHub  

---

# Sprint 0 – Planificación

## Objetivo del Sprint 0
Preparar la base del proyecto: documentación inicial, setup del repositorio, modelos y organización en GitHub (Kanban, Issues, Milestones).

---

## Product Backlog (referencia)
Las historias de usuario ya están definidas y cargadas como *issues*.  
Se organizarán en **milestones** según módulos:

- Sprint 0  
- MVP Administración  
- Gestión de Mantenimiento  
- Finanzas  
- App Conductores – Viajes  
- App Conductores – Comisiones  

---

## Sprint Backlog – Sprint 0

### 1. Documentación inicial
- [ ] Redactar documento de requisitos IEEE 830  
- [ ] Escribir `README.md` con descripción, instalación y stack  

### 2. Modelado
- [ ] Crear **Diagrama de Clases UML** (versión inicial)  
- [ ] Definir **DER (Diagrama Entidad-Relación)** de la base de datos  

### 3. Organización en GitHub
- [ ] Configurar **Project Kanban** (columnas: Backlog, To Do, In Progress, Done)  
- [ ] Cargar **issues** (ya disponibles)  
- [ ] Agrupar por **Milestones** (MVP Administración, Finanzas, etc.)  
- [ ] Asignar responsables iniciales  

---

## Entregables de las ceremonias

| Ceremonia | Entregable |
|-----------|-------------|
| Sprint Planning | Sprint Backlog registrado en Wiki, tareas asignadas |
| Daily Scrum | Registro breve diario de avances y bloqueos en Wiki o Kanban |
| Sprint Review | Video demostrativo (5–10 min) y logros documentados |
| Sprint Retrospective | Registro de feedback y plan de mejoras |

---

## Sprint 0 - Síntesis de la reunión
En la reunión de planificación del **Sprint 0**, el equipo definió como objetivo preparar la base documental y técnica del proyecto.  
Se acordó dividir el trabajo en cuatro bloques: **Documentación inicial, Modelado, Organización en GitHub y Configuración del tablero Kanban.**  

Resultados esperados:
- Documento de requisitos IEEE 830.  
- `README.md` inicial.  
- Diagramas de clases y DER.  
- Tablero Kanban operativo con issues organizadas por milestone.  

---

## Sprint 1 – Desarrollo Inicial

### Objetivo
Comenzar el desarrollo del frontend y la persistencia de datos en el backend mediante consola.

### Bloques de trabajo
1. **Frontend:** desarrollo del sitio web navegable con tres páginas mínimas (Home, Servicios/Productos y Contacto), aplicando CSS y Bootstrap, con diseño responsive.  
2. **Backend:** implementación de registro y login con roles (usuario y administrador), gestión de usuarios y ejecución por consola.  
3. **Base de datos:** diseño lógico y físico de las entidades (*Usuarios*, *Roles*, *Comisiones*), script SQL y documentación DER y de clases.  

### Resultados esperados
- Sitio web funcional y responsive con navegación básica.  
- Backend operativo con registro y login.  
- Base de datos MySQL normalizada y documentada.  
- Diagramas actualizados y documentación consolidada.  

**Documento de historias de usuario:**  
[Historias_de_Usuario_Sprint1.xlsx](https://github.com/user-attachments/files/22374514/Historias_de_Usuario_Sprint1.xlsx)

---

## Videos del Sprint 0

**Daily:**  
[Ver en Google Drive](https://drive.google.com/file/d/1v9q63MRm3SBd90xPphJcDNpB3wvCRrLL/view?usp=sharing)  

**Review (Revisión):**  
[Ver en Google Drive](https://drive.google.com/file/d/1uJQ2LoecCYvSO6GUpc8BxTyT0-zZTa3a/view?usp=sharing)

---

# Sprint 2 – Construcción Final del Proyecto Web

**Periodo:** Octubre 2025  

## Objetivo
Consolidar el desarrollo **full stack** del proyecto, completando el frontend navegable, backend funcional, base de datos y documentación IEEE 830.  
El objetivo fue lograr un sistema estable, documentado y desplegado.

---

## Sprint Planning  
**Fecha:** 10/10/2025  

### Acuerdos principales
- Definir estructura del proyecto full stack (frontend + backend).  
- Tomás y Ángel: desarrollo HTML y JS.  
- Verónica y Tobias: backend y base de datos.  
- Gonzalo y Lanfranco: documentación, Kanban y control de versiones.  
- Se establecieron fechas de revisión y checklist de entregables.  
- Se vincularon issues y tareas (US/TK) con milestone **Sprint 2**.  

---

## Dailys

### 11/10/2025
| Integrante | Avance | Bloqueos |
|-------------|---------|-----------|
| Tomás | Inicio del maquetado de Home y Contacto | Ninguno |
| Ángel | Estilos CSS y pruebas Bootstrap | Ninguno |
| Verónica | Configuración inicial de la base de datos | Ajuste de credenciales |
| Tobias | Scripts Python para login y registro | Errores en rutas SQL |
| Gonzalo | Revisión de Wiki e issues | Ninguno |
| Lanfranco | Coordinación general y Kanban | Ninguno |

### 12/10/2025
| Integrante | Avance | Bloqueos |
|-------------|---------|-----------|
| Tomás | Finalizó Home y Galería | Validación responsive |
| Ángel | Validaciones JS y favicon | Bug en evento onclick |
| Verónica | Creación de tablas Usuarios, Roles y Comisiones | Validar constraints |
| Tobias | CRUD de Usuarios y Comisiones | JOIN incorrecto |
| Gonzalo | Vinculación de tareas con US | Ninguno |
| Lanfranco | Revisión de commits y seguimiento | Ninguno |

---

## Sprint Review  

**Fecha:** 13/10/2025  

**Contenido presentado:**
- Navegación funcional entre Home, Galería y Contacto.  
- Validaciones JS en formularios de login y registro.  
- Envío de correo funcional (simulado) desde `contacto.html`.  
- Backend con CRUD de comisiones y usuarios.  
- Scripts SQL actualizados con JOIN.  

**Video Review:**  
[Ver presentación](https://drive.google.com/file/d/1examplelink/view?usp=sharing)

---

## Sprint Retrospective  

| Integrante | Evaluación / Aprendizaje | Mejora propuesta |
|-------------|--------------------------|------------------|
| Tomás | Cumplió con el desarrollo del frontend. | Mejorar modularidad del CSS. |
| Ángel | Avance sólido en validaciones JS. | Optimizar DOM y automatizar pruebas. |
| Verónica | Base de datos estable. | Revisar normalización. |
| Tobias | Backend funcional. | Documentar métodos Python. |
| Gonzalo | Coordinación efectiva. | Revisar PR diarios. |
| Lanfranco | Seguimiento claro del Kanban. | Hacer reuniones más breves. |

---

## Novedades del equipo  
- Se agregó favicon y se mejoró la semántica HTML.  
- Validaciones JS en login, registro y contacto.  
- Ejemplo funcional de envío de correo (simulado).  
- Refactor del backend: nuevos módulos `repositorio_comision.py` y `servicio_comision.py`.  
- Documentación IEEE830, DER y Diagramas de Clases actualizados en PDF.  

---

### Historias de Usuario – Sprint 2

[Historias_de_Usuario_Sprint2.xlsx](https://github.com/user-attachments/files/22374514/Historias_de_Usuario_Sprint2.xlsx)

---

## Documentación actualizada

| Documento | Enlace |
|------------|--------|
| IEEE 830 – Requerimientos | [Ver DOCX](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Documento%20IEEE%20830.docx) - [Ver PDF](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Documento%20IEEE%20830.pdf) |
| Diseño y Documentación de la Base de Datos | [Ver Markdown](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Dise%C3%B1o%20y%20Documentaci%C3%B3n%20de%20la%20Base%20de%20Datos.md) |
| Diagrama DER | [Ver PDF](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/diagramas/Diagrama%20entidad-relaci%C3%B3n.pdf) |
| Diagrama de Clases | [Ver PDF](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/diagramas/Diagrama%20de%20clases.pdf) |
| Modelos de Casos de Uso | [Ver Markdown](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Modelos%20de%20Casos%20de%20uso.md) |

---

## Entregables del Sprint 2

- Frontend desplegado en GitHub Pages:  
  [https://devcordoba.github.io/logisticom-2do-cuatrimestre/](https://devcordoba.github.io/logisticom-2do-cuatrimestre/)  
- Backend funcional con scripts SQL actualizados.  
- Diagramas DER y de clases (PDF).  
- Documento IEEE830 revisado.  
- Casos de uso documentados y vinculados.  

---

**Sprint cerrado el:** 13/10/2025  
