# LogistiCom – Documento de Requisitos (IEEE 830)

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Descripción General](#descripción-general)
3. [Requisitos Específicos](#requisitos-específicos)
4. [Suposiciones y Dependencias](#suposiciones-y-dependencias)
5. [Apéndices](#apéndices)
6. [Diagramas](#diagramas)

---

## Introducción

### Propósito
LogistiCom es un sistema de gestión para empresas que trabajan con **comisiones de paquetería**, permitiendo la visualización organizada de datos, administración diaria, trazabilidad de envíos y control financiero básico.

### Alcance del sistema
- Gestión de usuarios y conductores.
- Registro, modificación y eliminación de vehículos.
- Registro de viajes y cálculo de comisiones.
- Gestión de ingresos, egresos y carteras.
- Registro y consulta de mantenimientos de vehículos.
- Plataforma web y app multiplataforma para conductores.

### Definiciones y Acrónimos
| Término | Definición |
|---------|------------|
| MVP | Minimum Viable Product |
| DER | Diagrama Entidad-Relación |
| Kanban | Tablero de tareas visual |
| Usuario | Administrador o Conductor que utiliza el sistema |

### Referencias
- IEEE Std 830-1998, Software Requirements Specification.
- GitHub Repository: [link al repo]

---

## Descripción General

### Perspectiva del producto
Dos módulos principales:
- **Web App – Administración:** gestión central de la plataforma.
- **App Conductores:** registro de viajes y consulta de comisiones.

Ambos trabajan integrados sobre base de datos relacional, asegurando trazabilidad de todas las operaciones.

## Documentación de Roles y Responsabilidades

En el proyecto **LogistiCom**, cada miembro del equipo tiene un rol definido dentro del marco de Scrum, con responsabilidades específicas:

| Rol | Nombre | Responsabilidades |
|-----|--------|-----------------|
| Product Owner | Gonzalo Nicolás Quiroga | Gestiona el Product Backlog, prioriza historias de usuario y valida entregables. |
| Scrum Master | Lanfranco Darel Caballero | Facilita ceremonias, supervisa flujo de trabajo y merges en GitHub. |
| Developer | Lanfranco Darel Caballero | Desarrollo de funcionalidades asignadas y pruebas unitarias. |
| Developer | Tomás Agustín Huespe | Desarrollo de funcionalidades asignadas y documentación técnica. |
| Developer | Gonzalo Nicolás Quiroga | Desarrollo de funcionalidades asignadas y testing. |
| Developer | Ángel Nicolás Rivero | Desarrollo de funcionalidades asignadas y soporte en integración. |
| Developer | Verónica Analía Gagliardi | Testing, documentación, asistencia en desarrollo y revisión de pull requests. |
| Developer | Tobias Molina | Desarrollo de funcionalidades asignadas y soporte en integración. |

> Nota: Los roles pueden solaparse según las necesidades del sprint y se espera colaboración entre todos los integrantes del equipo.

### Funciones principales

#### Web App – Administración
- Panel de Control: supervisión de viajes, comisiones y estado general.
- Gestión de Conductores y Usuarios: crear, modificar, eliminar cuentas.
- Gestión de Vehículos: registrar, modificar o eliminar vehículos.
- Mantenimiento: registrar mantenimientos y estado de vehículos.
- Finanzas: registrar y visualizar ingresos y egresos.
- Carteras: gestionar cuentas y fondos de la empresa.

#### App Conductores
- Viajes: crear, modificar o eliminar viajes.
- Comisiones: visualizar, corregir o reclamar comisiones.

### Características de los usuarios
- **Administrador:** gestiona la plataforma completa.
- **Conductor:** registra su actividad y visualiza comisiones.

### Restricciones
- Compatible con navegadores modernos y dispositivos móviles.
- Base de datos relacional (MySQL, PostgreSQL o similar).
- Desarrollo en lenguajes multiplataforma ([definir tecnologías]).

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
- Conductores y administradores con acceso a internet.
- Servidor y repositorio configurados por el equipo de desarrollo.
- Publicación final en servidor que cumpla requisitos técnicos.
- Integraciones con sistemas externos planificadas en sprints futuros.

---

## Apéndices
- Diagramas UML y DER: se incluyen en la sección de Diagramas.
- Glosario técnico.
- Referencias IEEE y documentación interna.

---

## Diagramas

### Diagrama de Clases (Mermaid)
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
    Vehiculo "1" -- "*" Mantenimiento
    Finanzas "1" -- "*" Cartera
```

# 🏁 Sprint 0 – Planificación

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
    Vehiculo "1" -- "*" Mantenimiento
    Finanzas "1" -- "*" Cartera


```

## 🎯 Objetivo del Sprint 0
Preparar la base del proyecto: documentación inicial, setup del repositorio, modelos y organización en GitHub (Kanban, Issues, Milestones).

---

## 📋 Product Backlog (referencia)
Las historias de usuario ya están definidas y cargadas como *issues*.  
Se organizarán en **milestones** según módulos:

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

## Entregables de Sprint

| Ceremonia | Entregable |
|-----------|------------|
| Sprint Planning | Sprint Backlog registrado en Wiki, tareas asignadas a miembros del equipo |
| Daily Scrum | Registro breve diario de avances y bloqueos en Wiki o Kanban |
| Sprint Review | Video demostrativo (5-10 min) y descripción de logros subido a Wiki y foro |
| Sprint Retrospective | Registro de feedback, lecciones aprendidas y plan de mejoras en Wiki |

---

## Cronograma de Sprints

| Sprint | Fechas | Objetivo | Entregables |
|--------|--------|----------|-------------|
| Sprint 0 | DD/MM - DD/MM | Preparación de documentación inicial y setup del repositorio | IEEE 830, README, Diagramas UML y DER, Kanban/Issues/Milestones |
| Sprint 1 | DD/MM - DD/MM | Implementación de MVP Administración – Gestión de usuarios y vehículos | Funcionalidades básicas de panel de control y registro de vehículos |
| Sprint 2 | DD/MM - DD/MM | Gestión de viajes y comisiones para conductores | CRUD de viajes, visualización de comisiones |
| Sprint 3 | DD/MM - DD/MM | Gestión financiera | Registro y visualización de ingresos, egresos y carteras |
| Sprint 4 | DD/MM - DD/MM | Integración y pruebas finales | Ajustes, testing y entrega del producto |

## 👥 Asignación de responsables

| Tarea                        | Responsable |
|------------------------------|-------------|
| IEEE 830                     | Ana         |
| README.md                    | Juan        |
| Diagrama de Clases UML       | Pedro       |
| DER                          | María       |
| Configuración Kanban/Milestone | Juan      |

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

