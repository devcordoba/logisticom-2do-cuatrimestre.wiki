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

