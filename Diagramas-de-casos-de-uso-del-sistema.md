```mermaid
flowchart LR
    Administrador([Administrador])
    UsuarioOperativo([Usuario Operativo])
    Sistema([Sistema])

    subgraph "Inicio de sesión"
        UC1(Restablecer credenciales)
        UC2(Iniciar Sesión por tipo de usuario)
        UC3(Registrar acceso)
        UC4(Bloquear usuario inactivo)
        UC5(Gestionar registro de personal)
        UC6(Asignar/Modificar roles y permisos)
    end

    Administrador --- UC2
    Administrador --- UC5
    UsuarioOperativo --- UC2
    Sistema --- UC3

    UC1 -. "<<Extends>>" .-> UC2
    UC2 -. "<<Include>>" .-> UC3
    UC4 -. "<<Extends>> (por inactividad)" .-> UC5
    UC5 -. "<<Include>>" .-> UC6
```

```mermaid
flowchart LR
    Administrador([Administrador])
    Sistema([Sistema])

    subgraph "Catalogo"
        UC1(Modificar/Eliminar productos)
        UC2(Crear/Configurar menu base)
        UC3(Validar integridad del Catalogo)
        UC4(Gestionar adiciones opcionales)
        UC5(Actualizar precios y descripciones dinamicamente)
    end

    Administrador --- UC2
    Administrador --- UC4
    Sistema --- UC3
    Sistema --- UC5

    UC1 -. "<<Extends>> (Si el producto ya existe)" .-> UC2
    UC2 -. "<<Include>>" .-> UC3
    UC4 -. "<<Extends>> (Personalizacion de producto)" .-> UC2
    UC4 -. "<<Include>>" .-> UC5
```

```mermaid
flowchart LR
    Cajero([Cajero])
    Despachador([Despachador])
    Sistema([Sistema])

    subgraph "Gestión de Pedidos"
        UC1(Armar combo paso a paso)
        UC2(Validar Reglas del armado de combos)
        UC3(Cancelar pedido)
        UC4(Crear nuevo pedido)
        UC5(Calcular costo total automatico)
        UC6(Modificar pedido en curso)
        UC7(Aplicar descuento promocional)
    end

    Cajero --- UC4
    Despachador --- UC4
    Sistema --- UC2
    Sistema --- UC5
    Sistema --- UC7

    UC1 -. "<<Include>>" .-> UC2
    UC1 -. "<<Extends>> (Si selecciona opcion combo)" .-> UC4
    UC3 -. "<<Extends>> (Si el cliente desiste)" .-> UC4
    UC4 -. "<<Include>>" .-> UC5
    UC6 -. "<<Extends>> (Si el cliente cambia de opinion)" .-> UC4
    UC7 -. "<<Extends>> (Si coincide horario/dia)" .-> UC4
```

```mermaid
flowchart LR
    Cocina([Cocina])
    Cajero([Cajero])
    Despachador([Despachador])
    Sistema([Sistema])

    subgraph "Flujo y Notificación"
        UC1(Revertir estado de pedido)
        UC2(Actualizar estado del pedido)
        UC3(Disparar aviso automatico)
        UC4(Registrar cambio en bitacora de actividad)
        UC5(Filtrar vista Visual por rol)
        UC6(Visualizar tablero de pedidos)
    end

    Cocina --- UC2
    Cocina --- UC6
    Cajero --- UC2
    Cajero --- UC6
    Despachador --- UC2
    Despachador --- UC6
    Sistema --- UC3
    Sistema --- UC4

    UC1 -. "<<Extends>> (En caso de error humano)" .-> UC2
    UC2 -. "<<Include>>" .-> UC3
    UC2 -. "<<Include>>" .-> UC4
    UC5 -. "<<Extends>> (Adapta UI segun area)" .-> UC6
```

```mermaid
flowchart LR
    Administrador([Administrador])
    Cajero([Cajero])
    Sistema([Sistema])

    subgraph "Caja y Reportes"
        UC1(Consultar historial de Cierres)
        UC2(Exportar reporte historico)
        UC3(Visualizar promociones temporales)
        UC4(Ejecutar cierre de caja oficial)
        UC5(Procesar y consolidar transacciones del dia)
        UC6(Generar reporte detallado de ventas)
    end

    Administrador --- UC1
    Cajero --- UC3
    Cajero --- UC4
    Sistema --- UC5
    Sistema --- UC6

    UC2 -. "<<Extends>> (Para contabilidad externa)" .-> UC1
    UC4 -. "<<Include>>" .-> UC5
    UC4 -. "<<Include>>" .-> UC6
```

Código desarrollado a partir de Gemini tomando de base los diagramas hechos a mano