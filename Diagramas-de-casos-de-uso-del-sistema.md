### 1. Operación Dual e Interfaz de Carta (`RF-02`, `RF-12`)

```mermaid
flowchart LR
    Operador([Operador])
    Sistema([Sistema])

    subgraph "Interfaz Dual y Consulta de Carta"
        UC1(Seleccionar modo de ejecución al iniciar)
        UC2(Operar mediante interfaz de Consola)
        UC3(Operar mediante interfaz gráfica Swing)
        UC4(Visualizar carta de rollos, combos y promociones)
        UC5(Formatear vista unificada del menú)
    end

    Operador --- UC1
    Operador --- UC4
    Sistema --- UC5

    UC2 -. "«Extend» (Modo texto)" .-> UC1
    UC3 -. "«Extend» (Modo ventana)" .-> UC1
    UC4 -. "«Include»" .-> UC5
```

### 2. Personalización de Platos y Armado de Combos (`RF-03`, `RF-04`, `RF-05`)

```mermaid
flowchart LR
    Operador([Operador Consola / GUI])
    Sistema([Sistema])

    subgraph "Personalización y Armado de Productos"
        UC1(Seleccionar rollo maki base)
        UC2(Agregar adiciones opcionales - Decorator)
        UC3(Actualizar precio y descripción dinámicamente)
        UC4(Armar combo Bento Box paso a paso - Builder)
        UC5(Validar integridad del combo completo)
    end

    Operador --- UC1
    Operador --- UC4
    Sistema --- UC3
    Sistema --- UC5

    UC2 -. "«Extend» (Si elige tempura o salsa)" .-> UC1
    UC2 -. "«Include»" .-> UC3
    UC4 -. "«Include»" .-> UC5
```

### 3. Gestión del Pedido, Descuentos y Deshacer (`RF-01`, `RF-06`, `RF-07`, `RF-08`)

```mermaid
flowchart LR
    Cajero([Cajero / Operador])
    Sistema([Sistema])

    subgraph "Gestión del Pedido"
        UC1(Crear nuevo pedido secuencial)
        UC2(Agregar producto o combo al pedido)
        UC3(Deshacer última acción Undo - Command)
        UC4(Aplicar estrategia de descuento - Strategy)
        UC5(Calcular subtotal, ahorro y total automático)
    end

    Cajero --- UC1
    Cajero --- UC2
    Cajero --- UC4
    Sistema --- UC5

    UC2 -. "«Include»" .-> UC5
    UC3 -. "«Extend» (Si hay error al agregar)" .-> UC2
    UC4 -. "«Include»" .-> UC5
```

### 4. Ciclo de Vida del Pedido y Notificaciones (`RF-09`, `RF-10`)

```mermaid
flowchart LR
    Cocina([Cocina / Barra Sushi])
    Despachador([Despachador])
    Cajero([Cajero])
    Sistema([Sistema])

    subgraph "Ciclo de Vida y Notificaciones"
        UC1(Avanzar estado del pedido - State)
        UC2(Cancelar pedido)
        UC3(Notificar pantallas y caja en tiempo real - Observer)
        UC4(Actualizar detalle en interfaz activa)
    end

    Cocina --- UC1
    Despachador --- UC1
    Despachador --- UC2
    Cajero --- UC2
    Sistema --- UC3
    Sistema --- UC4

    UC1 -. "«Include»" .-> UC3
    UC2 -. "«Include»" .-> UC3
    UC3 -. "«Include»" .-> UC4
```

### 5. Facturación Simulada y Auditoría de Caja (`RF-11`, `RF-10`)

```mermaid
flowchart LR
    Cajero([Cajero])
    Sistema([Sistema])

    subgraph "Facturación y Auditoría de Caja"
        UC1(Seleccionar método de pago simulado)
        UC2(Registrar pago y emitir factura de venta)
        UC3(Validar pedido no vacío ni cancelado)
        UC4(Bloquear modificaciones tras el pago)
        UC5(Registrar eventos de caja en auditoria.log)
    end

    Cajero --- UC1
    Cajero --- UC2
    Sistema --- UC3
    Sistema --- UC4
    Sistema --- UC5

    UC2 -. "«Include»" .-> UC1
    UC2 -. "«Include»" .-> UC3
    UC2 -. "«Include»" .-> UC4
```

Código desarrollado a partir de Gemini tomando de base los diagramas hechos a mano