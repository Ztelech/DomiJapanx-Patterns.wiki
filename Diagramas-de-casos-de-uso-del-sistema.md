```mermaid
usecaseDiagram
    actor Administrador
    actor UsuarioOperativo as Usuario Operativo
    actor Sistema

    package "Inicio de sesión" {
        usecase "Restablecer credenciales" as UC1
        usecase "Iniciar Sesión por tipo de usuario" as UC2
        usecase "Registrar acceso" as UC3
        usecase "Bloquear usuario inactivo" as UC4
        usecase "Gestionar registro de personal" as UC5
        usecase "Asignar/Modificar roles y permisos" as UC6
    }

    Administrador -- UC2
    Administrador -- UC5
    UsuarioOperativo -- UC2
    Sistema -- UC3

    UC1 ..> UC2 : <<Extends>>
    UC2 ..> UC3 : <<Include>>
    UC4 ..> UC5 : <<Extends>> (por inactividad)
    UC5 ..> UC6 : <<Include>>
```

```mermaid
usecaseDiagram
    actor Administrador
    actor Sistema

    package "Catalogo" {
        usecase "Modificar/Eliminar productos" as UC1
        usecase "Crear/Configurar menu base" as UC2
        usecase "Validar integridad del Catalogo" as UC3
        usecase "Gestionar adiciones opcionales" as UC4
        usecase "Actualizar precios y descripciones dinamicamente" as UC5
    }

    Administrador -- UC2
    Administrador -- UC4
    Sistema -- UC3
    Sistema -- UC5

    UC1 ..> UC2 : <<Extends>> (Si el producto ya existe)
    UC2 ..> UC3 : <<Include>>
    UC4 ..> UC2 : <<Extends>> (Personalizacion de producto)
    UC4 ..> UC5 : <<Include>>
```

```mermaid
usecaseDiagram
    actor Cajero
    actor Despachador
    actor Sistema

    package "Gestión de Pedidos" {
        usecase "Armar combo paso a paso" as UC1
        usecase "Validar Reglas del armado de combos" as UC2
        usecase "Cancelar pedido" as UC3
        usecase "Crear nuevo pedido" as UC4
        usecase "Calcular costo total automatico" as UC5
        usecase "Modificar pedido en curso" as UC6
        usecase "Aplicar descuento promocional" as UC7
    }

    Cajero -- UC4
    Despachador -- UC4
    Sistema -- UC2
    Sistema -- UC5
    Sistema -- UC7

    UC1 ..> UC2 : <<Include>>
    UC1 ..> UC4 : <<Extends>> (Si selecciona opcion combo)
    UC3 ..> UC4 : <<Extends>> (Si el cliente desiste)
    UC4 ..> UC5 : <<Include>>
    UC6 ..> UC4 : <<Extends>> (Si el cliente cambia de opinion)
    UC7 ..> UC4 : <<Extends>> (Si coincide horario/dia)
```

```mermaid
usecaseDiagram
    actor Cocina
    actor Cajero
    actor Despachador
    actor Sistema

    package "Flujo y Notificación" {
        usecase "Revertir estado de pedido" as UC1
        usecase "Actualizar estado del pedido" as UC2
        usecase "Disparar aviso automatico" as UC3
        usecase "Registrar cambio en bitacora de actividad" as UC4
        usecase "Filtrar vista Visual por rol" as UC5
        usecase "Visualizar tablero de pedidos" as UC6
    }

    Cocina -- UC2
    Cocina -- UC6
    Cajero -- UC2
    Cajero -- UC6
    Despachador -- UC2
    Despachador -- UC6
    Sistema -- UC3
    Sistema -- UC4

    UC1 ..> UC2 : <<Extends>> (En caso de error humano)
    UC2 ..> UC3 : <<Include>>
    UC2 ..> UC4 : <<Include>>
    UC5 ..> UC6 : <<Extends>> (Adapta UI segun area)
```

```mermaid
usecaseDiagram
    actor Administrador
    actor Cajero
    actor Sistema

    package "Caja y Reportes" {
        usecase "Consultar historial de Cierres" as UC1
        usecase "Exportar reporte historico" as UC2
        usecase "Visualizar promociones temporales" as UC3
        usecase "Ejecutar cierre de caja oficial" as UC4
        usecase "Procesar y consolidar transacciones del dia" as UC5
        usecase "Generar reporte detallado de ventas" as UC6
    }

    Administrador -- UC1
    Cajero -- UC3
    Cajero -- UC4
    Sistema -- UC5
    Sistema -- UC6

    UC2 ..> UC1 : <<Extends>> (Para contabilidad externa)
    UC4 ..> UC5 : <<Include>>
    UC4 ..> UC6 : <<Include>>
```

Código desarrollado a partir de Gemini tomando de base los diagramas hechos a mano