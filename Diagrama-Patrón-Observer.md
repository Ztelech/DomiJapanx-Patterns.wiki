```mermaid
classDiagram
    class Pedido {
        -id: int
        -estado: EstadoPedido
        -observers: List~PedidoObserver~
        +suscribir(PedidoObserver o) void
        +desuscribir(PedidoObserver o) void
        +notificarObservers() void
        ~setEstado(EstadoPedido nuevoEstado) void
        +avanzar() void
        +cancelar() void
    }

    class PedidoObserver {
        <<interface>>
        +actualizar(Pedido p) void
    }

    class PantallaBarraSushi {
        +actualizar(Pedido p) void
    }

    class PantallaDespachador {
        +actualizar(Pedido p) void
    }

    class SistemaCaja {
        +actualizar(Pedido p) void
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +avanzarEstado() void
        +cancelarPedido() void
        +actualizar(Pedido p) void
    }

    %% Relaciones exactas del código
    Pedido "1" o--> "0..*" PedidoObserver : notifica a
    PantallaBarraSushi ..|> PedidoObserver : «implementa»
    PantallaDespachador ..|> PedidoObserver : «implementa»
    SistemaCaja ..|> PedidoObserver : «implementa»
    PedidoController ..|> PedidoObserver : «implementa»
    PedidoController "1" --> "1" Pedido : orquesta

    %% Etiquetas de roles teóricos del patrón
    note for Pedido "Rol: Subject (ConcreteSubject)"
    note for PedidoObserver "Rol: Observer"
    note for PantallaBarraSushi "Rol: ConcreteObserver"
    note for PantallaDespachador "Rol: ConcreteObserver"
    note for SistemaCaja "Rol: ConcreteObserver"
    note for PedidoController "Rol: ConcreteObserver / Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Observer que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.