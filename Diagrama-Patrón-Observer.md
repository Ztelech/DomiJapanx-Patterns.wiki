```mermaid
classDiagram
    class Pedido {
        -id: String
        -estadoActual: EstadoPedido
        -estrategiaDescuento: DescuentoStrategy
        -observadores: List~PedidoObserver~
        -productos: List~Producto~
        -combos: List~Combo~
        +suscribir(PedidoObserver o)
        +cancelar(PedidoObserver o)
        +notificar()
        +cambiarEstado(EstadoPedido nuevoEstado)
        +avanzar()
        +agregarProducto(Producto p)
        +calcularTotal() double
    }

    class PedidoObserver {
        <<interface>>
        +actualizar(Pedido p)
    }

    class PantallaBarraSushi {
        +actualizar(Pedido p)
    }

    class PantallaDespachador {
        +actualizar(Pedido p)
    }

    class SistemaCaja {
        +actualizar(Pedido p)
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +ejecutarComando(Comando c)
        +avanzarEstadoPedido()
    }

    %% Relaciones exactas del patrón Observer
    Pedido "1" o--> "0..*" PedidoObserver : notifica a
    PantallaBarraSushi ..|> PedidoObserver : «implementa»
    PantallaDespachador ..|> PedidoObserver : «implementa»
    SistemaCaja ..|> PedidoObserver : «implementa»
    PedidoController "1" --> "1" Pedido : orquesta

    %% Etiquetas de roles teóricos del patrón
    note for Pedido "Rol: Subject (ConcreteSubject)"
    note for PedidoObserver "Rol: Observer"
    note for PantallaBarraSushi "Rol: ConcreteObserver"
    note for PantallaDespachador "Rol: ConcreteObserver"
    note for SistemaCaja "Rol: ConcreteObserver"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Observer que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.