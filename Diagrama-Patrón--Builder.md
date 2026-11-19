```mermaid
classDiagram
    class Combo {
        -platoPrincipal: Producto
        -bebida: Producto
        -acompanamiento: Producto
        -Combo(BentoBoxBuilder b)
        +getPrecioTotal() double
        +getDescripcion() String
    }

    class ComboBuilder {
        <<interface>>
        +buildPlato(Producto p) ComboBuilder
        +buildBebida(Producto b) ComboBuilder
        +buildAcompanamiento(Producto a) ComboBuilder
        +getCombo() Combo
    }

    class BentoBoxBuilder {
        -platoPrincipal: Producto
        -bebida: Producto
        -acompanamiento: Producto
        +BentoBoxBuilder()
        +buildPlato(Producto p) BentoBoxBuilder
        +buildBebida(Producto b) BentoBoxBuilder
        +buildAcompanamiento(Producto a) BentoBoxBuilder
        +getCombo() Combo
    }

    class DirectorArmado {
        -builder: ComboBuilder
        +DirectorArmado(ComboBuilder b)
        +construirCombo() Combo
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +ejecutarComando(Comando c)
    }

    %% Relaciones exactas del diagrama
    BentoBoxBuilder ..> Combo : «crea»
    BentoBoxBuilder ..|> ComboBuilder : «implementa»
    DirectorArmado --> ComboBuilder : usa
    PedidoController ..> DirectorArmado : invoca

    %% Etiquetas de roles teóricos del patrón
    note for Combo "Rol: Product"
    note for ComboBuilder "Rol: Builder"
    note for BentoBoxBuilder "Rol: ConcreteBuilder"
    note for DirectorArmado "Rol: Director"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Builder que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.
