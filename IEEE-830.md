# LogistiCom – Especificación de Requisitos de Software (IEEE 830)

## Tabla de Contenidos
1. [Introducción](#introducción)  
2. [Descripción General](#descripción-general)  
3. [Requisitos Específicos](#requisitos-específicos)  
4. [Suposiciones y Dependencias](#suposiciones-y-dependencias)  
5. [Apéndices](#apéndices)  
6. [Diagramas](#diagramas)  
7. [Planificación de Sprints](#planificación-de-sprints)  
8. [Glosario Técnico](#glosario-técnico)

---

## Introducción

### Propósito
LogistiCom es un sistema de gestión para empresas de **comisiones de paquetería**, que permite:

- Visualizar datos de manera organizada  
- Administrar usuarios, vehículos y viajes  
- Registrar ingresos, egresos y carteras  
- Mantener trazabilidad de operaciones  

### Alcance del sistema
- Gestión de usuarios y conductores  
- Registro, modificación y eliminación de vehículos  
- Registro de viajes y cálculo de comisiones  
- Gestión de ingresos, egresos y carteras  
- Registro y consulta de mantenimientos de vehículos  
- Plataforma web y app multiplataforma  

### Definiciones, Acrónimos y Abreviaturas
| Término | Definición |
|---------|------------|
| MVP | Minimum Viable Product |
| DER | Diagrama Entidad-Relación |
| Kanban | Tablero de tareas visual |
| Issue | Tarea o historia de usuario en GitHub |
| Sprint | Iteración de trabajo de 2 semanas |
| Product Backlog | Lista priorizada de tareas |
| Sprint Backlog | Tareas asignadas a un sprint |
| Usuario | Administrador o Conductor del sistema |

### Referencias
- IEEE Std 830-1998, Software Requirements Specification  
- GitHub Repository: [link al repo]  

---

## Descripción General

### Perspectiva del producto
Dos módulos principales:

- **Web App – Administración:** gestión central de la plataforma  
- **App Conductores:** registro de viajes y consulta de comisiones  

Ambos integrados mediante base de datos relacional, asegurando trazabilidad de operaciones.

### Funciones principales

#### Web App – Administración
- Panel de Control: supervisión de viajes, comisiones y estado general  
- Gestión de Conductores y Usuarios: CRUD de cuentas  
- Gestión de Vehículos: CRUD de vehículos  
- Mantenimiento: registro de mantenimientos  
- Finanzas: registro y visualización de ingresos/egresos  
- Carteras: gestión de cuentas y fondos  

#### App Conductores
- Viajes: CRUD de viajes  
- Comisiones: visualizar, corregir o reclamar  

### Características de los usuarios
- **Administrador:** gestiona toda la plataforma  
- **Conductor:** registra su actividad y consulta comisiones  

### Restricciones
- Compatible con navegadores modernos y móviles  
- Base de datos relacional (MySQL/PostgreSQL)  
- Desarrollo multiplataforma ([definir tecnologías])  

### Roles y Responsabilidades (Scrum)
| Rol | Nombre | Responsabilidades |
|-----|--------|-----------------|
| Product Owner | Gonzalo Nicolás Quiroga | Gestiona backlog, prioriza historias, valida entregables |
| Scrum Master | Lanfranco Darel Caballero | Facilita ceremonias, supervisa workflow y merges en GitHub |
| Developer | Lanfranco Darel Caballero | Desarrollo y pruebas unitarias |
| Developer | Tomás Agustín Huespe | Desarrollo de funcionalidades y documentación |
| Developer | Gonzalo Nicolás Quiroga | Desarrollo y testing |
| Developer | Ángel Nicolás Rivero | Desarrollo y soporte integración |
| Developer | Verónica Analía Gagliardi | Testing, documentación y revisión de pull requests |
| Developer | Tobias Molina | Desarrollo y soporte integración |

---

## Requisitos Específicos

### Requisitos Funcionales
| ID | Descripción | Módulo / Milestone |
|----|------------|------------------|
| RF-01 | Acceso a panel de control | MVP Administración |
| RF-02 | Crear cuentas de usuarios/conductores | MVP Administración |
| RF-03 | Modificar cuentas de usuarios/conductores | MVP Administración |
| RF-04 | Eliminar cuentas de usuarios/conductores | MVP Administración |
| RF-05 | Registrar vehículos | MVP Administración |
| RF-06 | Editar información de vehículos | MVP Administración |
| RF-07 | Eliminar vehículos | MVP Administración |
| RF-08 | Registrar mantenimiento de vehículo | Gestión de Mantenimiento |
| RF-09 | Consultar historial de mantenimiento | Gestión de Mantenimiento |
| RF-10 | Registrar ingresos y egresos | Finanzas |
| RF-11 | Visualizar reportes de ingresos/egresos | Finanzas |
| RF-12 | Crear carteras y cuentas asociadas | Finanzas |
| RF-13 | Modificar o eliminar carteras | Finanzas |
| RF-14 | Crear viaje | App Conductores – Viajes |
| RF-15 | Modificar viaje | App Conductores – Viajes |
| RF-16 | Eliminar viaje | App Conductores – Viajes |
| RF-17 | Visualizar comisiones generadas | App Conductores – Comisiones |
| RF-18 | Corregir o reclamar comisiones | App Conductores – Comisiones |

### Requisitos No Funcionales
| ID | Descripción |
|----|------------|
| RNF-01 | Tiempo de respuesta < 2 segundos |
| RNF-02 | Autenticación segura con usuario/contraseña |
| RNF-03 | Soporte de 50 usuarios concurrentes |
| RNF-04 | Registro de auditoría de acciones administrativas |
| RNF-05 | Escalabilidad para agregar módulos futuros |
| RNF-06 | Multiplataforma: acceso desde web y app móvil |

---

## Suposiciones y Dependencias
- Conductores y administradores con acceso a internet  
- Servidor y repositorio configurados por el equipo de desarrollo  
- Publicación final en servidor que cumpla requisitos técnicos  
- Integraciones con sistemas externos planificadas en sprints futuros  

---

## Apéndices
- Diagramas UML y DER: sección de Diagramas  
- Glosario técnico  
- Referencias IEEE y documentación interna  

---

## Diagramas

### Diagrama de Clases
```mermaid
classDiagram
class Usuario {
  -id: int
  -nombre: string
  -email: string
  -password: string
  -rol: string  <<ADMIN | CONDUCTOR>>
  +login()
  +logout()
}

class Administrador {
  -permisos: string  <<lista>>
}

class Conductor {
  -licencia: string
  -comisiones: float
  +crearViaje()
  +modificarViaje()
  +eliminarViaje()
}

class Vehiculo {
  -id: int
  -matricula: string
  -marca: string
  -modelo: string
  -anio: int
  -estado: string <<Activo | Inactivo>>
  +asignarConductor()
  +actualizarEstado()
}

class Mantenimiento {
  -id: int
  -fecha: date
  -descripcion: string
  -costo: float
  +registrar()
}

class Viaje {
  -id: int
  -origen: string
  -destino: string
  -fecha: date
  -distancia: float
  -estado: string <<Pendiente | Finalizado | Cancelado>>
  +crear()
  +modificar()
  +cancelar()
}

class Comision {
  -id: int
  -monto: float
  -estado: string <<Pendiente | Pagada | Reclamada>>
  +calcular()
  +reclamar()
}

class Finanzas {
  -id: int
  -tipo: string <<Ingreso | Egreso>>
  -monto: float
  -fecha: date
  -descripcion: string
  +registrar()
  +generarReporte()
}

class Cartera {
  -id: int
  -nombre: string
  -saldo: float
  +agregarCuenta()
  +modificar()
}

Usuario <|-- Administrador
Usuario <|-- Conductor
Conductor "1" -- "*" Viaje
Viaje "1" -- "1" Comision
Administrador "1" -- "*" Vehiculo
Vehiculo "*" -- "*" Mantenimiento
Finanzas "1" -- "*" Cartera
```

## Planificación de Sprints

### Sprint 0 – Planificación
```mermaid
erDiagram
USUARIO {
    int id_usuario PK
    string nombre
    string email
    string password
    enum rol
}
ADMINISTRADOR {
    int id_admin PK
    int id_usuario FK
}
CONDUCTOR {
    int id_conductor PK
    int id_usuario FK
    string licencia
}
VEHICULO {
    int id_vehiculo PK
    string matricula
    string marca
    string modelo
    int anio
    enum estado
    int id_admin FK
}
MANTENIMIENTO {
    int id_mantenimiento PK
    date fecha
    string descripcion
    float costo
    int id_vehiculo FK
}
VIAJE {
    int id_viaje PK
    string origen
    string destino
    date fecha
    float distancia
    enum estado
    int id_conductor FK
}
COMISION {
    int id_comision PK
    float monto
    enum estado
    int id_viaje FK
}
FINANZAS {
    int id_finanza PK
    enum tipo
    float monto
    date fecha
    string descripcion
}
CARTERA {
    int id_cartera PK
    string nombre
    float saldo
    int id_finanza FK
}
USUARIO ||--|| ADMINISTRADOR : "es"
USUARIO ||--|| CONDUCTOR : "es"
ADMINISTRADOR ||--o{ VEHICULO : "gestiona"
VEHICULO ||--o{ MANTENIMIENTO : "tiene"
CONDUCTOR ||--o{ VIAJE : "realiza"
VIAJE ||--|| COMISION : "genera"
FINANZAS ||--o{ CARTERA : "asigna"
```

## 🎯 Objetivo del Sprint 0
Preparar la base del proyecto: documentación inicial, setup del repositorio, modelos y organización en GitHub (Kanban, Issues, Milestones).

## 📋 Product Backlog (referencia)
- MVP Administración  
- Gestión de Mantenimiento  
- Finanzas  
- App Conductores – Viajes  
- App Conductores – Comisiones  

## ✅ Sprint Backlog – Sprint 0
### 1. Documentación inicial
- [ ] Redactar documento de requisitos IEEE 830  
- [ ] Escribir `README.md`  

### 2. Modelado
- [ ] Crear **Diagrama de Clases UML**  
- [ ] Definir **DER**  

### 3. Organización en GitHub
- [ ] Configurar **Project Kanban**  
- [ ] Cargar **issues**  
- [ ] Agrupar por **Milestones**  
- [ ] Asignar responsables iniciales  

## Entregables de Sprint
| Ceremonia | Entregable |
|-----------|------------|
| Sprint Planning | Sprint Backlog en Wiki, tareas asignadas |
| Daily Scrum | Registro diario de avances y bloqueos |
| Sprint Review | Video demostrativo (5-10 min) y descripción de logros |
| Sprint Retrospective | Feedback, lecciones aprendidas y plan de mejoras |

## Cronograma de Sprints
| Sprint | Fechas | Objetivo | Entregables |
|--------|--------|----------|-------------|
| Sprint 0 | DD/MM-DD/MM | Documentación inicial y setup | IEEE 830, README, Diagramas, Kanban/Issues/Milestones |
| Sprint 1 | DD/MM-DD/MM | MVP Administración | Panel de control y registro de vehículos |
| Sprint 2 | DD/MM-DD/MM | Gestión de viajes y comisiones | CRUD de viajes, visualización de comisiones |
| Sprint 3 | DD/MM-DD/MM | Gestión financiera | Registro y visualización de ingresos/egresos y carteras |
| Sprint 4 | DD/MM-DD/MM | Integración y pruebas finales | Ajustes, testing y entrega final |

---

## Glosario Técnico
- **Administrador:** usuario con permisos completos  
- **Conductor:** usuario que registra viajes y consulta comisiones  
- **CRUD:** Create, Read, Update, Delete  
- **DER:** Diagrama Entidad-Relación  
- **Kanban:** tablero de tareas visual  
- **Issue:** tarea o historia de usuario en GitHub  
- **MVP:** Minimum Viable Product  
- **Sprint:** iteración de 2 semanas  
- **Product Backlog:** lista priorizada de tareas  
- **Sprint Backlog:** tareas asignadas a un sprint  

---
