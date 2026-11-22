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
        +getNombre() String
        +getPrecioBase() double
        +getDescripcion() String
        +getPrecio() double
    }

    class AdicionDecorator {
        <<abstract>>
        -productoEnvuelto: Producto
        +AdicionDecorator(Producto p)
        #getProductoEnvuelto() Producto
        +getDescripcion() String
        +getPrecio() double
    }

    class ExtraSalsaAnguila {
        +ExtraSalsaAnguila(Producto p)
        +getCostoAdicion()$ double
        +getDescripcion() String
        +getPrecio() double
    }

    class ToppingTempura {
        +ToppingTempura(Producto p)
        +getCostoAdicion()$ double
        +getDescripcion() String
        +getPrecio() double
    }

    class PedidoController {
        -modelo: Pedido
        -vista: IVista
        -historial: HistorialComandos
        +crearRolloMaki(String nombre, double precioBase, boolean conTempura, int extrasSalsaAnguila) Producto
        +agregarProducto(Producto p) void
    }

    %% Relaciones exactas del código
    RolloMakiBase ..|> Producto : «implementa»
    AdicionDecorator ..|> Producto : «implementa»
    AdicionDecorator "1" o--> "1" Producto : envuelve
    ExtraSalsaAnguila --|> AdicionDecorator : extiende
    ToppingTempura --|> AdicionDecorator : extiende
    PedidoController ..> Producto : crea y envuelve

    %% Etiquetas de roles teóricos del patrón
    note for Producto "Rol: Component"
    note for RolloMakiBase "Rol: ConcreteComponent"
    note for AdicionDecorator "Rol: Decorator"
    note for ExtraSalsaAnguila "Rol: ConcreteDecorator"
    note for ToppingTempura "Rol: ConcreteDecorator"
    note for PedidoController "Rol: Client"
```
Se usó Gemini para traducir el diagrama de clases del patrón Decorator que se había hecho anteriormente en Visual Paradigm a código Mermaid y así poder visualizarlo directamente en la Wiki de GitHub.