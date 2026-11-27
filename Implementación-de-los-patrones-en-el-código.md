# Patrones de Diseño Implementados y Justificación Técnica

## 1. Arquitectura MVC y Núcleo Compartido

El sistema **DomiJapanX (Cocina Oculta)** separa responsabilidades mediante el patrón arquitectónico **Modelo–Vista–Controlador (MVC)**, permitiendo operar dos interfaces distintas (**Consola** y **Swing GUI**) sobre exactamente la misma lógica de negocio:

* **Raíz de composición (`Main`):** Centraliza la carta de rollos (`California $8.00`, `Philadelphia $9.50`, `Dragón $10.00`, `Kappa $6.00`) y los métodos de pago (`Efectivo`, `Tarjeta de Crédito/Débito`, `Nequi / Transferencia`). Ensambla el modelo, la vista y el controlador, y conecta los eventos de usuario mediante la clase puente `AccionesControlador` (que implementa `ConsolaView.Acciones` y `GuiView.Acciones`).
* **Vistas (`vista`):** `ConsolaView` y `GuiView` implementan el contrato `IVista` (`mostrarMenu()`, `mostrarDetallePedido(Pedido)`, `mostrarAlertaNotificacion(String)` y `mostrarFactura(Pedido, String)`), reutilizando la clase de utilidad *package-private* `FormatoPedido`. Ninguna vista contiene reglas de negocio ni referencia directa al controlador.
* **Controlador (`controlador`):** `PedidoController` coordina la creación de productos, la pila de comandos (`HistorialComandos`), el pago simulado (`pagarPedido`), el reinicio de pedidos (`nuevoPedido`) y actúa como `PedidoObserver` para reenviar notificaciones de estado a la vista sin romper el desacoplamiento MVC.
* **Modelo (`modelo`):** `Pedido` es el núcleo del dominio y articula cuatro roles simultáneos: **Contexto** (*State*), **Subject** (*Observer*), **Receptor** (*Command*) y **Contexto de cálculo** (*Strategy*).

---

## 2. Catálogo de los 6 Patrones Implementados

### 2.1. Builder *(Creacional)*
* **Roles en el código:**
  * **Product (`Combo`):** Implementa `Producto` para tratarse igual que cualquier artículo del pedido. Sus setters (`setPlatoPrincipal`, `setBebida`, `setAcompanamiento`) son *package-private* (solo accesibles desde `modelo`), garantizando inmutabilidad externa. Calcula su precio sumando las tres partes y valida integridad con `estaCompleto()`.
  * **Builder (`ComboBuilder`):** Interfaz que define los pasos `buildPlato()`, `buildBebida()`, `buildAcompanamiento()` y `getCombo()`.
  * **ConcreteBuilder (`BentoBoxBuilder`):** Construye el `"Bento Box"` integrando un `RolloMakiBase("Philadelphia", 9.50)` envuelto en `ToppingTempura` (`+$2.00`), más dos instancias de la clase anidada privada `ArticuloSimple` (`"Té Verde"` `$2.50` y `"Sopa Miso"` `$3.00`), para un total de `$17.00`. En `getCombo()` valida `estaCompleto()` (lanza `IllegalStateException` si falta un paso) y llama a `reiniciar()`.
  * **Director (`DirectorArmado`):** Fija el orden exacto de armado en `armarCombo()` y permite cambiar de builder en caliente con `setBuilder(ComboBuilder)`.
  * **Client (`PedidoController.crearComboBentoBox()`):** Instancia `new DirectorArmado(new BentoBoxBuilder())` y solicita `armarCombo()`.

---

### 2.2. Decorator *(Estructural)*

* **Roles en el código:**
  * **Component (`Producto`):** Interfaz común con `getDescripcion()` y `getPrecio()`.
  * **ConcreteComponent (`RolloMakiBase`):** Representa el rollo sin adiciones (`nombre`, `precioBase`), validando nombre no vacío y precio no negativo.
  * **Decorator (`AdicionDecorator`):** Clase abstracta que implementa `Producto`, guarda `private final Producto productoEnvuelto` y delega `getDescripcion()` y `getPrecio()`.
  * **ConcreteDecorators:**
    * `ToppingTempura`: suma `$2.00` y concatena `" + Topping Tempura"`.
    * `ExtraSalsaAnguila`: suma `$1.50` y concatena `" + Extra Salsa de Anguila"`.
  * **Client:** `PedidoController.crearRolloMaki(...)` (envuelve el rollo según las selecciones del usuario) y `BentoBoxBuilder.buildPlato()`.

---

### 2.3. Strategy *(Comportamiento)*

* **Roles en el código:**
  * **Strategy (`DescuentoStrategy`):** Interfaz con `double aplicarDescuento(double subtotal)`.
  * **ConcreteStrategies:**
    * `SinDescuento`: retorna el subtotal sin cambios (actúa como estrategia por defecto en `Pedido` para evitar comprobaciones de `null`).
    * `DescuentoHoraFelizSushi`: aplica un porcentaje configurable (por defecto `10.0%`), validando rango `0–100` y `subtotal >= 0`.
  * **Context (`Pedido`):** Almacena `private DescuentoStrategy descuento = new SinDescuento()`, permite intercambiarlo mediante `setDescuento(DescuentoStrategy)` y delega en `calcularTotal()` → `descuento.aplicarDescuento(calcularSubtotal())` (además de `calcularAhorro()`).
  * **Client:** `Main.AccionesControlador.cambiarHoraFeliz(boolean)` y `PedidoController.aplicarDescuento(DescuentoStrategy)`.

---

### 2.4. State *(Comportamiento)*

* **Roles en el código:**
  * **Context (`Pedido`):** Arranca en `new EstadoRecibido()`, delega `avanzar()` a `estado.avanzar(this)` y `cancelar()` a `estado.cancelar(this)`. Su método `setEstado(EstadoPedido)` es *package-private* (solo los estados del paquete `modelo` cambian la etapa) y dispara automáticamente `notificarObservers()`. Además, `permiteModificaciones()` restringe cambios de productos a `EstadoRecibido`.
  * **State (`EstadoPedido`):** Interfaz con `avanzar(Pedido p)`, `cancelar(Pedido p)` y `getNombre()`.
  * **ConcreteStates:**
    * `EstadoRecibido` (`"RECIBIDO"`): `avanzar()` → `EstadoPreparacion`; `cancelar()` → `EstadoCancelado`.
    * `EstadoPreparacion` (`"EN PREPARACIÓN"`): `avanzar()` → `EstadoDespachado`; `cancelar()` → `EstadoCancelado`.
    * `EstadoDespachado` (`"DESPACHADO"`): estado final; rechaza tanto `avanzar()` como `cancelar()` sin mutar el estado.
    * `EstadoCancelado` (`"CANCELADO"`): estado final; rechaza cualquier transición adicional.

---

### 2.5. Observer *(Comportamiento)*

* **Roles en el código:**
  * **Subject (`Pedido`):** Gestiona `List<PedidoObserver> observers` mediante `suscribir(PedidoObserver)`, `desuscribir(PedidoObserver)` y `notificarObservers()` (recorre una copia `new ArrayList<>(observers)` para prevenir `ConcurrentModificationException`). Solo notifica cuando cambia el estado en `setEstado(...)`.
  * **Observer (`PedidoObserver`):** Interfaz con `void actualizar(Pedido p)` (modelo *Pull*: cada observador consulta los datos que necesita del pedido).
  * **ConcreteObservers:**
    * `PantallaBarraSushi`: imprime los combos y productos a preparar en `EstadoPreparacion` y ordena detener preparación en `EstadoCancelado`.
    * `PantallaDespachador`: solicita repartidor en `EstadoPreparacion`, muestra total a cobrar en `EstadoDespachado` y libera repartidor en `EstadoCancelado`.
    * `SistemaCaja`: registra el evento en consola y lo persiste en `auditoria.log` en modo *append-only* (`StandardOpenOption.CREATE, StandardOpenOption.APPEND`) dentro de un método `synchronized` con fecha y hora (`yyyy-MM-dd HH:mm:ss`).
    * `PedidoController`: reenvía la alerta `"El pedido #X cambió a <ESTADO>."` a `IVista`, manteniendo a `Pedido` totalmente desacoplado de las vistas.

---

### 2.6. Command *(Comportamiento)*

* **Roles en el código:**
  * **Command (`Comando`):** Interfaz con `ejecutar()` y `deshacer()`.
  * **ConcreteCommand (`ComandoAgregarProducto`):** Encapsula el `Pedido` receptor, el `Producto` agregado y una bandera `ejecutado` que previene ejecuciones duplicadas o reversiones inválidas. `ejecutar()` invoca `pedido.agregarProducto(producto)` y `deshacer()` invoca `pedido.removerProducto(producto)`.
  * **Invoker (`HistorialComandos`):** Mantiene una pila LIFO (`Stack<Comando>`) con `guardarComando(Comando)` (ejecuta el comando y solo lo apila si no lanza excepción), `deshacerUltimo()`, `hayComandosParaDeshacer()`, `getCantidadComandos()` y `limpiar()`.
  * **Receiver (`Pedido`):** Ejecuta `agregarProducto(Producto)` y `removerProducto(Producto)` (elimina la última ocurrencia comparando por referencia `==` para revertir exactamente la instancia agregada).
  * **Client (`PedidoController`):** Crea los comandos en `agregarProducto(Producto)` y dispara la reversión en `deshacerUltimaAccion()`.

---

## 3. Resumen de Interacción entre Patrones

| Patrón | Categoría | Problema que resuelve en DomiJapanX | Clases principales | Principios SOLID |
| :--- | :--- | :--- | :--- | :--- |
| **Builder** | Creacional | Ensamblar el combo *Bento Box* paso a paso y validar que esté completo | `Combo`, `ComboBuilder`, `BentoBoxBuilder`, `DirectorArmado` | SRP, OCP, DIP |
| **Decorator** | Estructural | Combinar y repetir adiciones (*Tempura*, *Salsa de Anguila*) sin explosión de subclases | `Producto`, `RolloMakiBase`, `AdicionDecorator`, `ToppingTempura`, `ExtraSalsaAnguila` | OCP, SRP, LSP |
| **Strategy** | Comportamiento | Intercambiar políticas de descuento (*Sin descuento* / *Hora Feliz -10%*) en vivo | `Pedido`, `DescuentoStrategy`, `SinDescuento`, `DescuentoHoraFelizSushi` | OCP, SRP, DIP |
| **State** | Comportamiento | Controlar transiciones y bloqueos del ciclo de vida del pedido sin `if/switch` | `Pedido`, `EstadoPedido`, `EstadoRecibido`, `EstadoPreparacion`, `EstadoDespachado`, `EstadoCancelado` | SRP, OCP, LSP |
| **Observer** | Comportamiento | Notificar automáticamente cambios de estado a pantallas, auditoría (`auditoria.log`) y vista | `Pedido`, `PedidoObserver`, `PantallaBarraSushi`, `PantallaDespachador`, `SistemaCaja`, `PedidoController| ISP, DIP |