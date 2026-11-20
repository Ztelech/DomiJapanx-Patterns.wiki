```mermaid
classDiagram
    class Comando {
        <<interface>>
        +ejecutar() void
        +deshacer() void
    }

    class ComandoAgregarProducto {
        -pedido: Pedido
        -producto: Producto
        -ejecutado: boolean
        +ComandoAgregarProducto(Pedido p, Producto prod)
        +ejecutar() void
        +deshacer() void
    }

    class HistorialComandos {
        -historial: Stack~Comando~
        +guardarComando(Comando c) void
        +deshacerUltimo() boolean
        +hayComandosParaDeshacer() boolean
        +getCantidadComandos() int
        +limpiar() void
    }

    class Pedido {
        -id: int
        -productos: List~Producto~
        +agregarProducto(Producto p) void
        +removerProducto(Producto p) boolean
        +permiteModificaciones() boolean
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +agregarProducto(Producto p) void
        +deshacerUltimaAccion() void
    }

    %% Relaciones exactas del patrón Command
    ComandoAgregarProducto ..|> Comando : «implementa»
    HistorialComandos "1" o--> "0..*" Comando : apila
    ComandoAgregarProducto "1" --> "1" Pedido : receptor
    PedidoController "1" *--> "1" HistorialComandos : usa
    PedidoController ..> ComandoAgregarProducto : crea
    PedidoController "1" --> "1" Pedido : orquesta

    %% Etiquetas de roles teóricos del patrón
    note for Comando "Rol: Command"
    note for ComandoAgregarProducto "Rol: ConcreteCommand"
    note for HistorialComandos "Rol: Invoker"
    note for Pedido "Rol: Receiver"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Command que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.