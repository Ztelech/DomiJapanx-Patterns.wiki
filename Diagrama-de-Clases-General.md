```mermaid
classDiagram
    direction TB

    %% ==========================================
    %% CAPA CONTROLADOR (MVC + INVOKER COMMAND)
    %% ==========================================
    namespace controlador {
        class PedidoController {
            -modelo: Pedido
            -vista: IVista
            -historial: HistorialComandos
            -observersRegistrados: List~PedidoObserver~
            -pedidoPagado: boolean
            +iniciar() void
            +registrarObserver(PedidoObserver observer) void
            +getPedidoActual() Pedido
            +crearRolloMaki(String nombre, double precioBase, boolean conTempura, int extrasSalsaAnguila) Producto
            +crearComboBentoBox() Combo
            +agregarProducto(Producto p) void
            +deshacerUltimaAccion() void
            +aplicarDescuento(DescuentoStrategy d) void
            +avanzarEstado() void
            +cancelarPedido() void
            +pagarPedido(String metodoPago) boolean
            +nuevoPedido() void
            +actualizar(Pedido p) void
        }

        class HistorialComandos {
            -historial: Stack~Comando~
            +guardarComando(Comando c) void
            +deshacerUltimo() boolean
            +hayComandosParaDeshacer() boolean
            +getCantidadComandos() int
            +limpiar() void
        }
    }

    %% ==========================================
    %% CAPA VISTA (MVC)
    %% ==========================================
    namespace vista {
        class IVista {
            <<interface>>
            +mostrarMenu() void
            +mostrarDetallePedido(Pedido p) void
            +mostrarAlertaNotificacion(String msj) void
            +mostrarFactura(Pedido p, String metodoPago) void
        }

        class ConsolaView {
            +mostrarMenu() void
            +mostrarDetallePedido(Pedido p) void
            +mostrarAlertaNotificacion(String msj) void
            +mostrarFactura(Pedido p, String metodoPago) void
        }

        class GuiView {
            -ventana: JFrame
            -areaPedido: JTextArea
            -accionAvanzar: Runnable
            -accionCancelar: Runnable
            -accionDeshacer: Runnable
            +setAcciones(Runnable avanzar, Runnable cancelar, Runnable deshacer) void
            +mostrarMenu() void
            +mostrarDetallePedido(Pedido p) void
            +mostrarAlertaNotificacion(String msj) void
            +mostrarFactura(Pedido p, String metodoPago) void
        }

        class FormatoPedido {
            ~carta()$ String
            ~detalle(Pedido p)$ String
            ~factura(Pedido p, String metodoPago)$ String
        }
    }

    %% ==========================================
    %% CAPA MODELO (NÚCLEO Y 6 PATRONES)
    %% ==========================================
    namespace modelo {

        %% 1. Patrón Command
        class Comando {
            <<interface>>
            +ejecutar() void
            +deshacer() void
        }
        class ComandoAgregarProducto {
            -pedido: Pedido
            -producto: Producto
            -ejecutado: boolean
            +ejecutar() void
            +deshacer() void
        }

        %% 2. Patrón Strategy
        class DescuentoStrategy {
            <<interface>>
            +aplicarDescuento(double subtotal) double
        }
        class DescuentoHoraFelizSushi {
            -porcentaje: double
            +getPorcentaje() double
            +aplicarDescuento(double subtotal) double
        }
        class SinDescuento {
            +aplicarDescuento(double subtotal) double
        }

        %% 3. Patrón State
        class EstadoPedido {
            <<interface>>
            +avanzar(Pedido p) void
            +cancelar(Pedido p) void
            +getNombre() String
        }
        class EstadoRecibido {
            +avanzar(Pedido p) void
            +cancelar(Pedido p) void
            +getNombre() String
        }
        class EstadoPreparacion {
            +avanzar(Pedido p) void
            +cancelar(Pedido p) void
            +getNombre() String
        }
        class EstadoDespachado {
            +avanzar(Pedido p) void
            +cancelar(Pedido p) void
            +getNombre() String
        }
        class EstadoCancelado {
            +avanzar(Pedido p) void
            +cancelar(Pedido p) void
            +getNombre() String
        }

        %% 4. Patrón Observer y Núcleo Central
        class Pedido {
            -id: int
            -estado: EstadoPedido
            -descuento: DescuentoStrategy
            -productos: List~Producto~
            -combos: List~Combo~
            -observers: List~PedidoObserver~
            +avanzar() void
            +cancelar() void
            ~setEstado(EstadoPedido nuevoEstado) void
            +permiteModificaciones() boolean
            +suscribir(PedidoObserver o) void
            +desuscribir(PedidoObserver o) void
            +notificarObservers() void
            +agregarProducto(Producto p) void
            +removerProducto(Producto p) boolean
            +getProductos() List~Producto~
            +getCombos() List~Combo~
            +getCantidadArticulos() int
            +setDescuento(DescuentoStrategy d) void
            +calcularSubtotal() double
            +calcularTotal() double
            +calcularAhorro() double
        }

        class PedidoObserver {
            <<interface>>
            +actualizar(Pedido p) void
        }
        class PantallaBarraSushi {
            +actualizar(Pedido p) void
        }
        class PantallaDespachador {
            +actualizar(Pedido