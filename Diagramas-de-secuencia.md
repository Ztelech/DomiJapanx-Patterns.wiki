```mermaid
sequenceDiagram
    actor Cocina as Cajero / Cocina
    participant GuiView as Gui View / Console View
    participant PedidoController as Pedido Controller
    participant HistorialComandos as Historial Comandos
    participant Pedido
    participant EstadoActual as Estado Actual
    participant PantallaBarraSushi as Pantalla Barra Sushi
    participant PantallaDespachador as Pantalla Despachador
    participant SistemaCaja as Sistema Caja

    Cocina->>GuiView: Nuevo Pedido ()
    GuiView->>PedidoController: nuevoPedido()
    PedidoController->>Pedido: new Pedido()
    PedidoController-->>GuiView: mostrarAlertaNotificacion("Se inició el nuevo pedido #X")
    PedidoController-->>GuiView: mostrarDetallePedido(Pedido)

    Cocina->>GuiView: Agregar Producto (producto)
    GuiView->>PedidoController: agregarProducto(producto)
    PedidoController->>HistorialComandos: guardarComando(ComandoAgregarProducto)
    HistorialComandos->>Pedido: agregarProducto(producto)
    PedidoController-->>GuiView: mostrarDetallePedido(Pedido)

    Cocina->>GuiView: Clic Avanzar ()
    GuiView->>PedidoController: avanzarEstado()
    PedidoController->>Pedido: avanzar()
    Pedido->>EstadoActual: avanzar(this)
    EstadoActual->>Pedido: setEstado(EstadoPreparacion)
    Pedido->>Pedido: notificarObservers()
    Pedido->>PantallaBarraSushi: actualizar(this)
    Pedido->>PantallaDespachador: actualizar(this)
    Pedido->>SistemaCaja: actualizar(this)
    Pedido->>PedidoController: actualizar(this)
    PedidoController-->>GuiView: mostrarAlertaNotificacion("El pedido #X cambió a EN PREPARACIÓN.")
    PedidoController-->>GuiView: mostrarDetallePedido(Pedido)
```
```mermaid
sequenceDiagram
    actor Despachador
    participant GuiView as Gui View / Console View
    participant PedidoController as Pedido Controller
    participant Pedido
    participant EstadoActual as Estado Actual
    participant PantallaBarraSushi as Pantalla Barra Sushi
    participant PantallaDespachador as Pantalla Despachador
    participant SistemaCaja as Sistema Caja

    alt Si el cliente cancela
        Despachador->>GuiView: Clic Cancelar ()
        GuiView->>PedidoController: cancelarPedido()
        PedidoController->>Pedido: cancelar()
        Pedido->>EstadoActual: cancelar(this)
        EstadoActual->>Pedido: setEstado(EstadoCancelado)
        Pedido->>Pedido: notificarObservers()
        Pedido->>PantallaBarraSushi: actualizar(this)
        Pedido->>PantallaDespachador: actualizar(this)
        Pedido->>SistemaCaja: actualizar(this)
        Pedido->>PedidoController: actualizar(this)
        PedidoController-->>GuiView: mostrarAlertaNotificacion("El pedido #X cambió a CANCELADO.")
        PedidoController-->>GuiView: mostrarDetallePedido(Pedido)
    else Si el pedido se despacha
        Despachador->>GuiView: Clic Despachar ()
        GuiView->>PedidoController: avanzarEstado()
        PedidoController->>Pedido: avanzar()
        Pedido->>EstadoActual: avanzar(this)
        EstadoActual->>Pedido: setEstado(EstadoDespachado)
        Pedido->>Pedido: notificarObservers()
        Pedido->>PantallaBarraSushi: actualizar(this)
        Pedido->>PantallaDespachador: actualizar(this)
        Pedido->>SistemaCaja: actualizar(this)
        Pedido->>PedidoController: actualizar(this)
        PedidoController-->>GuiView: mostrarAlertaNotificacion("El pedido #X cambió a DESPACHADO.")
        PedidoController-->>GuiView: mostrarDetallePedido(Pedido)
    end
```
Código desarrollado a partir de Gemini tomando de base los diagramas hechos a mano