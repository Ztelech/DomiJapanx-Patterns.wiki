```mermaid
classDiagram
    direction TB

    %% ==========================================
    %% CAPA CONTROLADOR / INVOKER (COMMAND)
    %% ==========================================
    namespace controlador {
        class PedidoController {
            -modelo: Pedido
            -vista: IVista
            -historial: HistorialComandos
            +crearPedido()
            +ejecutarComando(Comando c)
            +deshacerUltimaAccion()
            +avanzarEstadoPedido()
            +actualizarVista()
        }
        
        %% Patrón Command (Historial e Invocador)
        class HistorialComandos {
            -pilaComandos: Stack~Comando~
            +guardarComando(Comando c)
            +deshacerUltimo()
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
        
        %% 1. Patrón Command (Comandos concretos)
        class Comando {
            <<interface>>
            +ejecutar()
            +deshacer()
        }
        class ComandoAgregarProducto {
            -pedido: Pedido
            -producto: Producto
            +ejecutar()
            +deshacer()
        }

        %% 2. Patrón Strategy (Descuentos/Promociones)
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

        %% 3. Patrón State (Máquina de estados del pedido)
        class EstadoPedido {
            <<interface>>
            +avanzar(Pedido p)
            +cancelar(Pedido p)
        }
        class EstadoRecibido {
            +avanzar(Pedido p)
            +cancelar(Pedido p)
        }
        class EstadoPreparacion {
            +avanzar(Pedido p)
            +cancelar(Pedido p)
        }
        class EstadoDespachado {
            +avanzar(Pedido p)
            +cancelar(Pedido p)
        }

        %% Núcleo y 4. Patrón Observer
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
            +cancelar()
            +agregarProducto(Producto p)
            +removerProducto(Producto p)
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

        %% 5. Patrón Decorator (Productos personalizables)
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

        %% 6. Patrón Builder (Armado de Combos)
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
    PedidoController --> Pedido : "orquesta"
    ConsolaView ..|> IVista
    GuiView ..|> IVista

    %% Relaciones Command
    PedidoController *-- HistorialComandos : "usa"
    HistorialComandos o-- Comando : "guarda pila"
    ComandoAgregarProducto ..|> Comando
    ComandoAgregarProducto --> Pedido : "receptor"
    
    %% Relaciones State
    Pedido o-- EstadoPedido : "estado actual"
    EstadoRecibido ..|> EstadoPedido
    EstadoPreparacion ..|> EstadoPedido
    EstadoDespachado ..|> EstadoPedido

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