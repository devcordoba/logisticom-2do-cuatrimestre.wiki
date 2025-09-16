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
- Lenguajes/herramientas: Wordpress inc, XAMPP, Docker (A definir ...)
- Base de datos: MariaDB  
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

# Historias de Usuario - Sprint 1

| ID    | Rol             | Característica / Funcionalidad                           | Razón / Resultado                                           | Escenario | Criterio de aceptación (Título) | Contexto                                       | Evento                                    | Resultado / Comportamiento esperado                                         | Prioridad | Dependencia       |
|-------|-----------------|----------------------------------------------------------|-------------------------------------------------------------|-----------|---------------------------------|------------------------------------------------|-------------------------------------------|----------------------------------------------------------------------------|-----------|-------------------|
| US 01 | Visitante       | Acceder a landing page navegable                         | Conocer el sitio y su propósito rápidamente                 | 1         | Acceso a la Home                | El visitante entra a la URL principal           | Ingresa a la web                           | Se muestra landing page con navegación básica                               | Alta      | Ninguna           |
| US 02 | Visitante       | Ver página de servicios/productos con galería             | Conocer opciones antes de comprar/contactar                 | 1         | Visualizar galería              | El visitante accede a la sección productos      | Selecciona “Productos” en el menú          | Se muestran fotos y descripciones de productos/servicios                    | Alta      | US 01             |
| US 03 | Visitante       | Llenar formulario de contacto                            | Enviar consultas o solicitar información                    | 1         | Envío de formulario             | El visitante accede a la página de contacto     | Completa campos y presiona “Enviar”        | El sistema envía datos y muestra mensaje de confirmación                    | Media     | US 01             |
| US 04 | Usuario         | Sitio responsive                                         | Visualizar correctamente en cualquier dispositivo           | 1         | Responsive design                | El usuario entra desde móvil o desktop          | Navega entre páginas                       | Se ajusta diseño a la pantalla sin perder funcionalidad                     | Alta      | US 01, US 02, US 03 |
| US 05 | Nuevo usuario   | Registro con nombre, email y contraseña                   | Acceder a sus datos personales en el sistema                | 1         | Registro válido                  | Usuario está en pantalla de registro            | Completa formulario y confirma             | Se crea un nuevo usuario con datos almacenados correctamente                | Alta      | BD lista (US 11,12)|
| US 06 | Usuario         | Iniciar sesión                                           | Acceder a sus funciones según rol                           | 1         | Login exitoso                   | Usuario registrado está en pantalla de login    | Ingresa credenciales válidas               | Se accede al sistema con menú según su rol                                  | Alta      | US 05             |
| US 07 | Usuario estándar| Ver y editar datos personales                            | Mantener información actualizada                            | 1         | Edición de datos                 | Usuario estándar ha iniciado sesión             | Accede a “Mi perfil” y edita datos         | Se actualizan y guardan los datos correctamente                             | Media     | US 06             |
| US 08 | Administrador   | Listar usuarios                                          | Gestionar permisos y base de datos limpia                   | 1         | Visualizar lista de usuarios     | Admin inicia sesión                             | Selecciona “Gestionar usuarios”            | Se muestra listado de usuarios registrados                                  | Alta      | US 06             |
| US 09 | Administrador   | Cambiar roles y eliminar usuarios                        | Mantener control del sistema                                | 1         | Gestión de roles                 | Admin accede a panel de usuarios                | Cambia rol o elimina un usuario            | Se actualiza base de datos y refleja cambios                                | Alta      | US 08             |
| US 10 | Desarrollador   | Backend ejecutable por consola                           | Probar funcionalidades sin interfaz gráfica                 | 1         | Menú en consola                  | Desarrollador ejecuta backend en consola        | Selecciona opción en menú textual          | El sistema responde según opción (login, registro, gestión)                 | Alta      | US 05, US 06       |
| US 11 | Desarrollador   | Modelo lógico y físico de la BD                          | Asegurar integridad y normalización de datos                | 1         | Modelo de BD listo               | Se diseña modelo en Workbench u otra herramienta| Genera modelo lógico y físico              | Se visualizan entidades y relaciones correctas                              | Alta      | Ninguna           |
| US 12 | Desarrollador   | Script SQL con tablas y relaciones                       | Inicializar fácilmente la base de datos                     | 1         | Script funcional                 | Se genera script SQL                            | Ejecuta script en MySQL                    | BD se crea correctamente con claves y restricciones                         | Alta      | US 11             |
| US 13 | Evaluador / Dev | Ver diagramas (DER, relacional, clases)                  | Entender estructura y funcionamiento del sistema            | 1         | Diagramas generados              | Se documenta proyecto                           | Accede a la documentación                  | Diagramas visibles en el README o docs del repo                             | Media     | US 11, US 12      |


## Entregables de Sprint

| Ceremonia | Entregable |
|-----------|------------|
| Sprint Planning | Sprint Backlog registrado en Wiki, tareas asignadas a miembros del equipo |
| Daily Scrum | Registro breve diario de avances y bloqueos en Wiki o Kanban |
| Sprint Review | Video demostrativo (5-10 min) y descripción de logros subido a Wiki y foro |
| Sprint Retrospective | Registro de feedback, lecciones aprendidas y plan de mejoras en Wiki |

---

## 📝 Síntesis de la reunión
En la reunión de planificación del **Sprint 0**, el equipo definió como objetivo preparar la base documental y técnica del proyecto.  
Se acordó dividir el trabajo en cuatro bloques: **Documentación inicial, Modelado, Organización en GitHub y Configuración del tablero Kanban**.  

Cada miembro asumió una tarea específica para asegurar el cumplimiento del objetivo.  
El resultado esperado de Sprint 0 es contar con:  

- Documento de requisitos IEEE 830  
- `README.md` inicial  
- Diagramas de clases y DER  
- Tablero Kanban operativo con issues organizadas en milestones  

---

## Video SPRINT 0 - Daily:

https://drive.google.com/file/d/1v9q63MRm3SBd90xPphJcDNpB3wvCRrLL/view?usp=sharing

## Video SPRINT 0 - Review (Revisión):

https://drive.google.com/file/d/1uJQ2LoecCYvSO6GUpc8BxTyT0-zZTa3a/view?usp=sharing