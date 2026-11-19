```mermaid
classDiagram
    class Producto {
        <<interface>>
        +getDescripcion() String
        +getPrecio() double
    }

    class RolloMakiBase {
        -nombre: String
        -precioBase: double
        +RolloMakiBase(String nombre, double precioBase)
        +getDescripcion() String
        +getPrecio() double
    }

    class AdicionDecorator {
        <<abstract>>
        #productoWrappeado: Producto
        +AdicionDecorator(Producto p)
        +getDescripcion() String
        +getPrecio() double
    }

    class ExtraSalsaAnguila {
        +ExtraSalsaAnguila(Producto p)
        +getDescripcion() String
        +getPrecio() double
    }

    class ToppingTempura {
        +ToppingTempura(Producto p)
        +getDescripcion() String
        +getPrecio() double
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +ejecutarComando(Comando c)
    }

    %% Relaciones exactas del patrón Decorator
    RolloMakiBase ..|> Producto : «implementa»
    AdicionDecorator ..|> Producto : «implementa»
    AdicionDecorator "1" o--> "1" Producto : envuelve
    ExtraSalsaAnguila --|> AdicionDecorator : extiende
    ToppingTempura --|> AdicionDecorator : extiende
    PedidoController ..> Producto : usa y envuelve

    %% Etiquetas de roles teóricos del patrón
    note for Producto "Rol: Component"
    note for RolloMakiBase "Rol: ConcreteComponent"
    note for AdicionDecorator "Rol: Decorator"
    note for ExtraSalsaAnguila "Rol: ConcreteDecorator"
    note for ToppingTempura "Rol: ConcreteDecorator"
    note for PedidoController "Rol: Client (vía Command)"
```
Se usó Gemini para traducir el diagrama de clases del patrón Decorator que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.