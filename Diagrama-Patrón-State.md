```mermaid
classDiagram
    class Pedido {
        -id: int
        -estado: EstadoPedido
        +avanzar() void
        +cancelar() void
        ~setEstado(EstadoPedido nuevoEstado) void
        +permiteModificaciones() boolean
        +notificarObservers() void
    }

    class EstadoPedido {
        <<interface>>
        +avanzar(Pedido p) void
        +cancelar(Pedido p) void
        +getNombre() String
    }

    class EstadoRecibido {
        +avanzar(Pedido p) void
        +cancelar(Pedido p) void
        +getNombre() String
    }

    class EstadoPreparacion {
        +avanzar(Pedido p) void
        +cancelar(Pedido p) void
        +getNombre() String
    }

    class EstadoDespachado {
        +avanzar(Pedido p) void
        +cancelar(Pedido p) void
        +getNombre() String
    }

    class EstadoCancelado {
        +avanzar(Pedido p) void
        +cancelar(Pedido p) void
        +getNombre() String
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +avanzarEstado() void
        +cancelarPedido() void
    }

    %% Relaciones exactas del patrón State
    Pedido "1" o--> "1" EstadoPedido : estado actual
    EstadoRecibido ..|> EstadoPedido : «implementa»
    EstadoPreparacion ..|> EstadoPedido : «implementa»
    EstadoDespachado ..|> EstadoPedido : «implementa»
    EstadoCancelado ..|> EstadoPedido : «implementa»
    PedidoController "1" --> "1" Pedido : orquesta

    %% Etiquetas de roles teóricos del patrón
    note for Pedido "Rol: Context"
    note for EstadoPedido "Rol: State"
    note for EstadoRecibido "Rol: ConcreteState"
    note for EstadoPreparacion "Rol: ConcreteState"
    note for EstadoDespachado "Rol: ConcreteState"
    note for EstadoCancelado "Rol: ConcreteState"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón State que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.