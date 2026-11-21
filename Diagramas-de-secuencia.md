```mermaid
sequenceDiagram
    actor Cocina
    participant GuiView as Gui View / Console View
    participant PedidoController as Pedido Controller
    participant Pedido
    participant EstadoActual as Estado Actual
    participant PantallaBarraSushi as pantalla Barra Sushi
    participant PantallaDespachador as pantalla despachador

    Cocina->>GuiView: Crear Pedido ()
    GuiView->>PedidoController: agregar Producto(producto)
    Pedido->>Pedido: notificar Observers()
    Pedido->>PantallaBarraSushi: actualizar (this)
    Pedido-->>Cocina: mostrar AlertaNotificacion("Nuevo pedido en cola")

    Cocina->>GuiView: Clic Avanzar ()
    GuiView->>PedidoController: avanzar Estado ()
    PedidoController->>Pedido: avanzar ()
    Pedido->>EstadoActual: avanzar (this)
    EstadoActual->>Pedido: setEstado (Estado Preparacion)
    Pedido->>Pedido: notificar Observers()
    Pedido->>PantallaBarraSushi: actualizar (this)
    Pedido->>PantallaDespachador: actualizar (this)
    Pedido-->>Cocina: mostrar AlertaNotificacion("Pedido marcado como Listo")
```
```mermaid
sequenceDiagram
    actor Despachador
    participant GuiView as Gui View
    participant PedidoController as Pedido Controller
    participant Pedido
    participant EstadoActual as Estado Actual
    participant PantallaDespachador as pantalla despachador
    participant PantallaBarraSushi as pantalla Barra Sushi
    participant SistemaCaja as Sistema Caja

    alt si el cliente cancela
        Despachador->>GuiView: clic Cancelar ()
        GuiView->>PedidoController: cancelar Pedido ()
        PedidoController->>Pedido: cancelar ()
        Pedido->>EstadoActual: cancelar (this)
        EstadoActual->>Pedido: setEstado (Estado Cancelado)
        Pedido->>Pedido: notificar Observers()
        Pedido->>PantallaBarraSushi: actualizar (this)
        Pedido->>PantallaDespachador: actualizar (this)
        PedidoController-->>GuiView: mostrar Detalle Pedido (Pedido)
        GuiView-->>Despachador: mostrar AlertaNotificacion("Pedido cancelado")
    else si el pedido se despacha
        Despachador->>GuiView: clic Despachar ()
        GuiView->>PedidoController: avanzar Estado ()
        PedidoController->>Pedido: avanzar ()
        Pedido->>EstadoActual: avanzar (this)
        EstadoActual->>Pedido: setEstado (Estado Despachado)
        Pedido->>Pedido: notificar Observers()
        Pedido->>PantallaDespachador: actualizar (this)
        Pedido->>SistemaCaja: actualizar (this)
        PedidoController-->>GuiView: mostrar Detalle Pedido (Pedido)
        GuiView-->>Despachador: mostrar AlertaNotificacion("Pedido entregado al Repartidor")
    end
```
Código desarrollado a partir de Gemini tomando de base los diagramas hechos a mano