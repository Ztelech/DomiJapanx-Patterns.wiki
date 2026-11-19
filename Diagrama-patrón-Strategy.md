```mermaid
classDiagram
    class Pedido {
        -id: String
        -estadoActual: EstadoPedido
        -estrategiaDescuento: DescuentoStrategy
        -observadores: List~PedidoObserver~
        -productos: List~Producto~
        -combos: List~Combo~
        +setEstrategiaDescuento(DescuentoStrategy e)
        +calcularTotal() double
        +agregarProducto(Producto p)
        +notificar()
    }

    class DescuentoStrategy {
        <<interface>>
        +aplicarDescuento(double subtotal) double
    }

    class DescuentoHoraFelizSushi {
        +aplicarDescuento(double subtotal) double
    }

    class SinDescuento {
        +aplicarDescuento(double subtotal) double
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +ejecutarComando(Comando c)
    }

    %% Relaciones exactas del patrón Strategy
    Pedido "1" o--> "1" DescuentoStrategy : usa
    DescuentoHoraFelizSushi ..|> DescuentoStrategy : «implementa»
    SinDescuento ..|> DescuentoStrategy : «implementa»
    PedidoController "1" --> "1" Pedido : orquesta
    PedidoController ..> DescuentoStrategy : selecciona

    %% Etiquetas de roles teóricos del patrón
    note for Pedido "Rol: Context"
    note for DescuentoStrategy "Rol: Strategy"
    note for DescuentoHoraFelizSushi "Rol: ConcreteStrategy"
    note for SinDescuento "Rol: ConcreteStrategy"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Strategy que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.