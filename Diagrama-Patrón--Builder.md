```mermaid
classDiagram
    class Producto {
        <<interface>>
        +getDescripcion() String
        +getPrecio() double
    }

    class Combo {
        -nombre: String
        -platoPrincipal: Producto
        -bebida: Producto
        -acompanamiento: Producto
        ~setPlatoPrincipal(Producto p) void
        ~setBebida(Producto b) void
        ~setAcompanamiento(Producto a) void
        +estaCompleto() boolean
        +getDescripcion() String
        +getPrecio() double
    }

    class ComboBuilder {
        <<interface>>
        +buildPlato() void
        +buildBebida() void
        +buildAcompanamiento() void
        +getCombo() Combo
    }

    class BentoBoxBuilder {
        -combo: Combo
        +BentoBoxBuilder()
        +buildPlato() void
        +buildBebida() void
        +buildAcompanamiento() void
        +getCombo() Combo
    }

    class DirectorArmado {
        -builder: ComboBuilder
        +DirectorArmado(ComboBuilder b)
        +setBuilder(ComboBuilder b) void
        +armarCombo() Combo
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +crearComboBentoBox() Combo
        +agregarProducto(Producto p) void
    }

    %% Relaciones exactas del código
    Combo ..|> Producto : «implementa»
    BentoBoxBuilder ..|> ComboBuilder : «implementa»
    BentoBoxBuilder ..> Combo : «crea»
    DirectorArmado "1" o--> "1" ComboBuilder : usa
    PedidoController ..> DirectorArmado : invoca

    %% Etiquetas de roles teóricos del patrón
    note for Combo "Rol: Product"
    note for ComboBuilder "Rol: Builder"
    note for BentoBoxBuilder "Rol: ConcreteBuilder"
    note for DirectorArmado "Rol: Director"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Builder que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.
