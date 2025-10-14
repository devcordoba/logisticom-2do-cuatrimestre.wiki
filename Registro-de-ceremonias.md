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

## 📝 Sprint 2 – Construcción final del proyecto web

### Frontend

- Producción del sitio web de la tienda navegable con estructura HTML, semántica, estilos CSS y Bootstrap.  
  Páginas web requeridas como mínimo: Home, Quiénes Somos, Contacto, Galería de productos o servicios (mínimo 4 elementos), con posibilidad de acceder a la descripción de cada producto o servicio.  
- Aplicar **Web Semántica** en toda la web (etiquetas HTML).  
- Incorporar **favicon**.  
- Formularios de **Login y Registro** con validaciones HTML y mensajes personalizados:  
  - Validación de tipos de input (text, number, email, date, select).  
  - `maxlength` y `minlength` en campos de nombres y apellido.  
  - Validación de DNI: `min=1000000` y `max=99999999`.  
- Formulario de **Contacto**: enviar correos mediante servicio SMTP.  

#### Validaciones específicas mediante JavaScript

1. **Login:** validar usuario y contraseña (hardcodeadas). Si las credenciales son correctas, navegar a la landing page.  
2. **Registro de Usuario:** validar que la contraseña y el reingreso sean iguales. Si las validaciones HTML y JS son correctas, navegar a la página de login.  

- El código debe pasar validaciones de **W3C HTML y CSS**:  
  - [HTML Validator](https://validator.w3.org/)  
  - [CSS Validator](https://jigsaw.w3.org/css-validator/)  
- Debe pasar **Lighthouse** (F12 → Lighthouse).  
- Subir a producción el frontend en **GitHub Pages** o hosting remoto.

[Link despliegue a GitHub Pages](https://devcordoba.github.io/logisticom-2do-cuatrimestre/)

---

### Backend

- Creación de la base de datos y entrega del **script SQL**.  
- Modelo de **Caso de Uso** de cada modularización.  
- **CRUD de Producto o Servicio** (Python, mínimo 1) y listados.  
- Mostrar por consola listado de productos o servicios; al menos una consulta deberá usar **JOIN** entre tablas.  
- Diagramas actualizados: **Clases, Modelo Relacional y DER**.  

[Modelo de caso de USO](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Modelos%20de%20Casos%20de%20uso.md)

### Documentación

[Documentación](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/)

---

## 🗂 Sprint 2 – Gestión de Proyectos (Módulo Full Stack)

### Actualización del WIKI y participación del equipo

1. **Planning**
   - Fecha: 10/10/2025
   - Acuerdos tomados:
     - Definir estructura de frontend y backend.
     - Distribución de roles y responsabilidades: Tomás y Ángel en frontend; Verónica y Tobias en backend; Gonzalo y Lanfranco supervisión y documentación.
     - Establecimiento de fechas de entrega parciales y revisión de historias de usuario.

2. **Dailys**
   - 11/10/2025:
     - Tomás: Inicio de maquetado de Home y Contacto.
     - Ángel: Diseño de estilos CSS y prueba de Bootstrap.
     - Verónica: Configuración inicial de base de datos MySQL.
     - Tobias: Desarrollo de scripts Python para login y registro.
     - Gonzalo: Revisión de WIKI y asignación de issues.
     - Lanfranco: Coordinación de tareas y actualización del tablero Kanban.
   - 12/10/2025:
     - Tomás: Finalización Home y Galería.
     - Ángel: Ajustes responsive y validaciones JS.
     - Verónica: Creación de tablas Usuarios, Roles y Comisiones.
     - Tobias: Implementación CRUD de Usuarios.
     - Gonzalo: Vinculación de tareas a historias de usuario.
     - Lanfranco: Seguimiento de avances y bloqueos.

3. **Review**
   - Video demo (5 min) presentado el 13/10/2025 mostrando:
     - Navegación funcional entre Home, Galería y Contacto.
     - Login y registro de usuario operativos.
     - Consulta de comisiones y listados de usuarios desde consola.
   - Enlace: [Sprint 2 Review Video](https://drive.google.com/file/d/1examplelink/view?usp=sharing)

4. **Retrospective**
   - Evaluación de equipo:
     - Tomás: Cumplió objetivos de frontend, recomienda mejor planificación de CSS.
     - Ángel: Buen avance en validaciones, sugiere automatizar pruebas JS.
     - Verónica: Base de datos lista, recomienda normalizar algunas tablas.
     - Tobias: Backend operativo, mejorar documentación de scripts.
     - Gonzalo: Coordinación efectiva, propone seguimiento más diario de tareas.
     - Lanfranco: Kanban actualizado, sugiere reuniones más cortas.

5. **Novedades del equipo**
   - Se agregaron nuevos íconos y favicon en frontend.
   - Se corrigieron errores menores en validaciones de registro.
   - Script SQL actualizado con relaciones JOIN.

6. **Enlaces de documentación actualizada**
   - [IEEE 830 – Requerimientos](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/IEEE830.pdf)
   - [Diagrama DER actualizado](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/DER.pdf)
   - [Diagrama de Clases](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Clases.pdf)
   - [Casos de Uso](https://github.com/devcordoba/logisticom-2do-cuatrimestre/blob/main/documentaci%C3%B3n/Modelos%20de%20Casos%20de%20uso.md)

7. **Plantilla de Historias de Usuario**
   - Épicas: Gestión de Usuarios, Gestión de Comisiones, Visualización de Reportes.
   - Historias de Usuario (Sprint Backlog):
     - US01: Registro y login de usuarios (TK01: Formulario validado en JS, TK02: Registro en MySQL)
     - US02: Listado de comisiones por usuario (TK01: Consulta JOIN, TK02: Visualización en consola)
     - US03: Actualización de perfil de usuario (TK01: CRUD Python, TK02: Validación de datos)
   - Todas las US cumplen métodos **INVEST** y **SMART**.

---

### Documentos del repositorio
- Subida de **IEEE 830** en PDF.
- Diagramas actualizados: DER, Clases y Relacional (PDF).

---

### Asignación de ISSUES y Milestones
- Milestone Sprint 2 creado.
- Ejemplo de asignación:
  - Tomás: Issue #12 – Maquetado Home
  - Ángel: Issue #13 – CSS y validaciones JS
  - Verónica: Issue #14 – Base de datos Usuarios y Roles
  - Tobias: Issue #15 – CRUD Python para login y registro
  - Gonzalo: Issue #16 – Documentación y vinculación de US
  - Lanfranco: Issue #17 – Seguimiento Kanban
- Tareas técnicas TK vinculadas a cada US mediante checklist y **Linked Issues**.

---

### Kanban
- Columnas: **Product Backlog**, **To Do**, **In Process**, **Finished**
- Tablero actualizado diariamente con avances y bloqueos.

---

### Commits y control de versiones
- Ramas utilizadas:
  - `main` → producción
  - `develop` → desarrollo colaborativo
  - `feature/*` → tareas individuales
- Convenciones aplicadas:
  - Conventional Commits
  - Pull Requests revisados antes de merge a `develop` o `main`

---

### Perfiles GitHub
- Todos los integrantes actualizaron foto y sección de habilidades adquiridas durante la cursada.

---
