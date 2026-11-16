classDiagram
    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        +agregarCombo(Combo c)
    }

    class DirectorArmado {
        -builder: ComboBuilder
        +DirectorArmado(ComboBuilder b)
        +construirCombo() Combo
    }

    class ComboBuilder {
        <<interface>>
        +buildPlato()
        +buildBebida()
        +buildAcompanamiento()
        +getCombo() Combo
    }

    class BentoBoxBuilder {
        -combo: Combo
        +BentoBoxBuilder()
        +buildPlato()
        +buildBebida()
        +buildAcompanamiento()
        +getCombo() Combo
    }

    class Combo {
        -platoPrincipal: Producto
        -bebida: Producto
        -acompanamiento: Producto
        +getPrecioTotal() double
        +getDescripcion() String
    }

    %% Relaciones
    PedidoController ..> DirectorArmado : invoca
    PedidoController ..> BentoBoxBuilder : configura
    DirectorArmado o--> ComboBuilder : usa
    BentoBoxBuilder ..|> ComboBuilder : implementa
    BentoBoxBuilder --> Combo : crea y valida

    %% Notas de Roles Teóricos (Exigencia de rúbrica)
    note for PedidoController "Rol: Client\n(Inicia la solicitud de armado)"
    note for DirectorArmado "Rol: Director\n(Orquesta el orden de los pasos)"
    note for ComboBuilder "Rol: Builder\n(Define interfaz de construcción)"
    note for BentoBoxBuilder "Rol: ConcreteBuilder\n(Ensambla partes y valida RF-12)"
    note for Combo "Rol: Product\n(Objeto complejo resultante)"