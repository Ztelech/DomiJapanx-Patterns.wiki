```mermaid
classDiagram
    direction TB

    %% ==========================================
    %% CAPA CONTROLADOR
    %% ==========================================
    namespace controlador {
        class PedidoController {
            -modelo: Pedido
            -vista: IVista
            +crearPedido()
            +agregarProducto(Producto p)
            +agregarCombo(Combo c)
            +cambiarEstadoPedido(String estado)
            +actualizarVista()
        }
    }

    %% ==========================================
    %% CAPA VISTA
    %% ==========================================
    namespace vista {
        class IVista {
            <<interface>>
            +mostrarMenu()
            +mostrarDetallePedido(Pedido p)
            +mostrarAlertaNotificacion(String msj)
        }
        class ConsolaView {
            +mostrarMenu()
            +mostrarDetallePedido(Pedido p)
            +mostrarAlertaNotificacion(String msj)
        }
        class GuiView {
            +mostrarMenu()
            +mostrarDetallePedido(Pedido p)
            +mostrarAlertaNotificacion(String msj)
        }
    }

    %% ==========================================
    %% CAPA MODELO (Lógica y Patrones)
    %% ==========================================
    namespace modelo {
        
        %% Patrón Strategy (Descuentos/Promociones)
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

        %% Núcleo y Patrón Observer
        class Pedido {
            -id: String
            -estado: String
            -estrategiaDescuento: DescuentoStrategy
            -observadores: List~PedidoObserver~
            -productos: List~Producto~
            -combos: List~Combo~
            +suscribir(PedidoObserver o)
            +cancelar(PedidoObserver o)
            +notificar()
            +cambiarEstado(String nuevoEstado)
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

        %% Patrón Decorator (Productos personalizables)
        class Producto {
            <<interface>>
            +getDescripcion() String
            +getPrecio() double
        }
        class RolloMakiBase {
            -nombre: String
            -precioBase: double
            +getDescripcion() String
            +getPrecio() double
        }
        class AdicionDecorator {
            <<abstract>>
            #productoWrappeado: Producto
            +getDescripcion() String
            +getPrecio() double
        }
        class ExtraSalsaAnguila {
            +getDescripcion() String
            +getPrecio() double
        }
        class ToppingTempura {
            +getDescripcion() String
            +getPrecio() double
        }

        %% Patrón Builder (Armado de Combos)
        class Combo {
            -platoPrincipal: Producto
            -bebida: Producto
            -acompanamiento: Producto
            +getPrecioTotal() double
            +getDescripcion() String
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
            +buildPlato()
            +buildBebida()
            +buildAcompanamiento()
            +getCombo() Combo
        }
        class DirectorArmado {
            -builder: ComboBuilder
            +construirCombo() Combo
        }
    }

    %% ==========================================
    %% RELACIONES ARQUITECTURALES
    %% ==========================================
    
    %% Relaciones MVC
    PedidoController --> IVista : "actualiza"
    PedidoController --> Pedido : "modifica"
    ConsolaView ..|> IVista
    GuiView ..|> IVista

    %% Relaciones Observer
    Pedido *-- PedidoObserver : "notifica a"
    PantallaBarraSushi ..|> PedidoObserver
    PantallaDespachador ..|> PedidoObserver
    SistemaCaja ..|> PedidoObserver

    %% Relaciones Decorator
    RolloMakiBase ..|> Producto
    AdicionDecorator ..|> Producto
    AdicionDecorator o-- Producto : "envuelve"
    ExtraSalsaAnguila --|> AdicionDecorator
    ToppingTempura --|> AdicionDecorator
    Pedido o-- Producto : "contiene"

    %% Relaciones Builder
    ComboBuilder ..> Combo : "crea"
    BentoBoxBuilder ..|> ComboBuilder
    DirectorArmado o-- ComboBuilder : "usa"
    Pedido o-- Combo : "contiene"

    %% Relaciones Strategy
    Pedido o-- DescuentoStrategy : "usa"
    DescuentoHoraFelizSushi ..|> DescuentoStrategy
    SinDescuento ..|> DescuentoStrategy