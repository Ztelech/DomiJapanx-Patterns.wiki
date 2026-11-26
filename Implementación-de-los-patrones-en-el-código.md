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

* **Problema real:** Un combo de la cocina oculta (*Bento Box*) está compuesto por tres partes obligatorias: plato principal (que además puede llevar adiciones), bebida y acompañamiento. Construirlo mediante un constructor largo sería ilegible y propenso a errores, mientras que exponer setters públicos permitiría que un combo circulara incompleto por el sistema.
* **Alternativa descartada:**
  * *Constructores telescópicos o setters públicos:* obligan a pasar parámetros rígidos o dejan objetos en estado inconsistente antes de completarse.
  * *Abstract Factory:* está diseñado para crear familias de productos independientes que combinan entre sí, no para ensamblar paso a paso un único producto compuesto con una secuencia fija.
* **Roles en el código:**
  * **Product (`Combo`):** Implementa `Producto` para tratarse igual que cualquier artículo del pedido. Sus setters (`setPlatoPrincipal`, `setBebida`, `setAcompanamiento`) son *package-private* (solo accesibles desde `modelo`), garantizando inmutabilidad externa. Calcula su precio sumando las tres partes y valida integridad con `estaCompleto()`.
  * **Builder (`ComboBuilder`):** Interfaz que define los pasos `buildPlato()`, `buildBebida()`, `buildAcompanamiento()` y `getCombo()`.
  * **ConcreteBuilder (`BentoBoxBuilder`):** Construye el `"Bento Box"` integrando un `RolloMakiBase("Philadelphia", 9.50)` envuelto en `ToppingTempura` (`+$2.00`), más dos instancias de la clase anidada privada `ArticuloSimple` (`"Té Verde"` `$2.50` y `"Sopa Miso"` `$3.00`), para un total de `$17.00`. En `getCombo()` valida `estaCompleto()` (lanza `IllegalStateException` si falta un paso) y llama a `reiniciar()`.
  * **Director (`DirectorArmado`):** Fija el orden exacto de armado en `armarCombo()` y permite cambiar de builder en caliente con `setBuilder(ComboBuilder)`.
  * **Client (`PedidoController.crearComboBentoBox()`):** Instancia `new DirectorArmado(new BentoBoxBuilder())` y solicita `armarCombo()`.

```mermaid
classDiagram
    class DirectorArmado {
        -builder: ComboBuilder
        +DirectorArmado(builder: ComboBuilder)
        +setBuilder(builder: ComboBuilder) void
        +armarCombo() Combo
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
        +buildPlato() void
        +buildBebida() void
        +buildAcompanamiento() void
        +getCombo() Combo
    }
    class Combo {
        -nombre: String
        -platoPrincipal: Producto
        -bebida: Producto
        -acompanamiento: Producto
        +estaCompleto() boolean
        +getDescripcion() String
        +getPrecio() double
    }
    DirectorArmado --> ComboBuilder : dirige
    BentoBoxBuilder ..|> ComboBuilder : implementa
    BentoBoxBuilder ..> Combo : construye
```

* **Relación con SOLID:** Cumple **SRP** (separa el proceso de ensamblaje de la representación del combo), **OCP** (agregar un nuevo combo como *Combo Pareja* solo requiere crear un nuevo `ComboBuilder` sin tocar `DirectorArmado` ni `Combo`) y **DIP** (`DirectorArmado` depende de la interfaz `ComboBuilder`).
* **Ventajas y desventajas:**
  * *Ventajas:* Impide entregar combos incompletos, reutiliza la secuencia de armado y combina limpiamente con Decorator en `buildPlato()`.
  * *Desventajas:* Introduce clases adicionales (`ComboBuilder`, `DirectorArmado`), lo cual sería excesivo para artículos simples de un solo paso.

---

### 2.2. Decorator *(Estructural)*

* **Problema real:** Un rollo maki base puede personalizarse dinámicamente con adiciones combinables e incluso repetibles (por ejemplo, `Topping Tempura` y múltiples porciones de `Extra Salsa de Anguila`, hasta 5 en la interfaz). Modelar cada combinación con herencia provocaría una explosión combinatoria de clases.
* **Alternativa descartada:**
  * *Herencia directa:* Con solo 4 rollos y distintas combinaciones/repeticiones de toppings, habría que crear decenas de subclases rígidas en tiempo de compilación.
  * *Composite:* Sirve para jerarquías en árbol parte-todo, no para añadir responsabilidades y costos incrementales envolviendo un único producto base.
* **Roles en el código:**
  * **Component (`Producto`):** Interfaz común con `getDescripcion()` y `getPrecio()`.
  * **ConcreteComponent (`RolloMakiBase`):** Representa el rollo sin adiciones (`nombre`, `precioBase`), validando nombre no vacío y precio no negativo.
  * **Decorator (`AdicionDecorator`):** Clase abstracta que implementa `Producto`, guarda `private final Producto productoEnvuelto` y delega `getDescripcion()` y `getPrecio()`.
  * **ConcreteDecorators:**
    * `ToppingTempura`: suma `$2.00` y concatena `" + Topping Tempura"`.
    * `ExtraSalsaAnguila`: suma `$1.50` y concatena `" + Extra Salsa de Anguila"`.
  * **Client:** `PedidoController.crearRolloMaki(...)` (envuelve el rollo según las selecciones del usuario) y `BentoBoxBuilder.buildPlato()`.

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
        +getDescripcion() String
        +getPrecio() double
    }
    class AdicionDecorator {
        <<abstract>>
        -productoEnvuelto: Producto
        #getProductoEnvuelto() Producto
        +getDescripcion() String
        +getPrecio() double
    }
    class ToppingTempura {
        -COSTO_ADICION: double = 2.00
        +getDescripcion() String
        +getPrecio() double
    }
    class ExtraSalsaAnguila {
        -COSTO_ADICION: double = 1.50
        +getDescripcion() String
        +getPrecio() double
    }
    RolloMakiBase ..|> Producto
    AdicionDecorator ..|> Producto
    AdicionDecorator --> Producto : envuelve
    ToppingTempura --|> AdicionDecorator
    ExtraSalsaAnguila --|> AdicionDecorator
```

* **Relación con SOLID:** Cumple **OCP** (añadir una nueva adición como *Queso Crema* es crear una subclase de `AdicionDecorator` sin modificar `RolloMakiBase`), **SRP** (cada decorador solo conoce su propio nombre y sobrecosto) y **LSP** (cualquier rollo decorado se almacena y calcula en `Pedido` o `Combo` exactamente igual que un `Producto` base).
* **Ventajas y desventajas:**
  * *Ventajas:* Combinación dinámica y repetible en tiempo de ejecución; elimina la explosión de subclases.
  * *Desventajas:* Muchas capas anidadas dificultan inspeccionar qué decoradores concretos envuelven a un objeto y generan más instancias pequeñas en memoria.

---

### 2.3. Strategy *(Comportamiento)*

* **Problema real:** El cálculo del total de un pedido varía según la política promocional activa (sin descuento o *Hora Feliz Sushi -10%*), y el operador debe poder activar o desactivar promociones en vivo antes de facturar sin modificar la clase `Pedido`.
* **Alternativa descartada:**
  * *Bloques `if/else` dentro de `Pedido.calcularTotal()`:* Cada campaña de marketing obligaría a abrir y editar `Pedido`, violando OCP y complicando las pruebas unitarias.
  * *Herencia (`PedidoHoraFeliz`):* Impediría cambiar la promoción dinámicamente sobre un pedido ya creado.
* **Roles en el código:**
  * **Strategy (`DescuentoStrategy`):** Interfaz con `double aplicarDescuento(double subtotal)`.
  * **ConcreteStrategies:**
    * `SinDescuento`: retorna el subtotal sin cambios (actúa como estrategia por defecto en `Pedido` para evitar comprobaciones de `null`).
    * `DescuentoHoraFelizSushi`: aplica un porcentaje configurable (por defecto `10.0%`), validando rango `0–100` y `subtotal >= 0`.
  * **Context (`Pedido`):** Almacena `private DescuentoStrategy descuento = new SinDescuento()`, permite intercambiarlo mediante `setDescuento(DescuentoStrategy)` y delega en `calcularTotal()` → `descuento.aplicarDescuento(calcularSubtotal())` (además de `calcularAhorro()`).
  * **Client:** `Main.AccionesControlador.cambiarHoraFeliz(boolean)` y `PedidoController.aplicarDescuento(DescuentoStrategy)`.

```mermaid
classDiagram
    class Pedido {
        <<Context>>
        -descuento: DescuentoStrategy
        +setDescuento(d: DescuentoStrategy) void
        +calcularSubtotal() double
        +calcularTotal() double
        +calcularAhorro() double
    }
    class DescuentoStrategy {
        <<interface>>
        +aplicarDescuento(subtotal: double) double
    }
    class SinDescuento {
        +aplicarDescuento(subtotal: double) double
    }
    class DescuentoHoraFelizSushi {
        -porcentaje: double
        +aplicarDescuento(subtotal: double) double
    }
    Pedido --> DescuentoStrategy : delega
    SinDescuento ..|> DescuentoStrategy
    DescuentoHoraFelizSushi ..|> DescuentoStrategy
```

* **Relación con SOLID:** Cumple **OCP** (nuevos descuentos como cupón fijo o 2x1 se agregan como clases nuevas), **SRP** (cada regla matemática vive aislada) y **DIP** (`Pedido` depende solo de la abstracción `DescuentoStrategy`).
* **Ventajas y desventajas:**
  * *Ventajas:* Cambio de política en tiempo de ejecución, pruebas unitarias aisladas por estrategia y ausencia de condicionales en `Pedido`.
  * *Desventajas:* El cliente debe conocer qué estrategia concreta instanciar y aumenta el número de clases si solo existieran una o dos reglas fijas.

---

### 2.4. State *(Comportamiento)*

* **Problema real:** Un pedido atraviesa un ciclo de vida con reglas estrictas (`RECIBIDO` → `EN PREPARACIÓN` → `DESPACHADO`, o `CANCELADO`). Las mismas operaciones (`avanzar()` y `cancelar()`) deben comportarse distinto en cada etapa: por ejemplo, se puede cancelar en `RECIBIDO` y `EN PREPARACIÓN`, pero jamás cuando ya está `DESPACHADO`.
* **Alternativa descartada:**
  * *`enum` + `switch/if` en `Pedido`:* Repite condicionales en `avanzar()`, `cancelar()` y futuras operaciones, convirtiendo `Pedido` en una clase rígida y difícil de mantener al agregar nuevas etapas (como `EN CAMINO` o `ENTREGADO`).
* **Roles en el código:**
  * **Context (`Pedido`):** Arranca en `new EstadoRecibido()`, delega `avanzar()` a `estado.avanzar(this)` y `cancelar()` a `estado.cancelar(this)`. Su método `setEstado(EstadoPedido)` es *package-private* (solo los estados del paquete `modelo` cambian la etapa) y dispara automáticamente `notificarObservers()`. Además, `permiteModificaciones()` restringe cambios de productos a `EstadoRecibido`.
  * **State (`EstadoPedido`):** Interfaz con `avanzar(Pedido p)`, `cancelar(Pedido p)` y `getNombre()`.
  * **ConcreteStates:**
    * `EstadoRecibido` (`"RECIBIDO"`): `avanzar()` → `EstadoPreparacion`; `cancelar()` → `EstadoCancelado`.
    * `EstadoPreparacion` (`"EN PREPARACIÓN"`): `avanzar()` → `EstadoDespachado`; `cancelar()` → `EstadoCancelado`.
    * `EstadoDespachado` (`"DESPACHADO"`): estado final; rechaza tanto `avanzar()` como `cancelar()` sin mutar el estado.
    * `EstadoCancelado` (`"CANCELADO"`): estado final; rechaza cualquier transición adicional.

```mermaid
classDiagram
    class Pedido {
        <<Context>>
        -estado: EstadoPedido
        +avanzar() void
        +cancelar() void
        ~setEstado(nuevoEstado: EstadoPedido) void
        +permiteModificaciones() boolean
    }
    class EstadoPedido {
        <<interface>>
        +avanzar(p: Pedido) void
        +cancelar(p: Pedido) void
        +getNombre() String
    }
    class EstadoRecibido
    class EstadoPreparacion
    class EstadoDespachado
    class EstadoCancelado

    Pedido --> EstadoPedido : estado actual
    EstadoRecibido ..|> EstadoPedido
    EstadoPreparacion ..|> EstadoPedido
    EstadoDespachado ..|> EstadoPedido
    EstadoCancelado ..|> EstadoPedido
```

* **Relación con SOLID:** Cumple **SRP** (cada clase encapsula únicamente las transiciones válidas de su etapa), **OCP** (agregar un estado intermedio no requiere modificar `Pedido`) y **LSP** (todos los estados son sustituibles mediante `EstadoPedido`).
* **Ventajas y desventajas:**
  * *Ventajas:* Elimina los condicionales de estado en `Pedido` y hace explícitas todas las transiciones válidas e inválidas.
  * *Desventajas:* Cada estado concreto conoce a su estado sucesor (acoplamiento controlado entre estados) y aumenta la cantidad de clases.

---

### 2.5. Observer *(Comportamiento)*

* **Problema real:** Cada vez que un pedido cambia de estado, deben reaccionar automáticamente múltiples interesados: la barra de sushi (para empezar o detener preparación), el despachador (para asignar o liberar repartidor), el sistema de caja (para registrar cobros/anulaciones en consola y en el archivo `auditoria.log`) y la vista activa a través del controlador.
* **Alternativa descartada:**
  * *Llamadas directas desde `Pedido` a cada pantalla/servicio:* Acopla el modelo de dominio a componentes externos y obliga a editar `Pedido` cada vez que se añade un canal nuevo.
  * *Polling (consulta periódica):* Cada pantalla preguntando continuamente el estado del pedido desperdicia recursos y complica la sincronización.
* **Roles en el código:**
  * **Subject (`Pedido`):** Gestiona `List<PedidoObserver> observers` mediante `suscribir(PedidoObserver)`, `desuscribir(PedidoObserver)` y `notificarObservers()` (recorre una copia `new ArrayList<>(observers)` para prevenir `ConcurrentModificationException`). Solo notifica cuando cambia el estado en `setEstado(...)`.
  * **Observer (`PedidoObserver`):** Interfaz con `void actualizar(Pedido p)` (modelo *Pull*: cada observador consulta los datos que necesita del pedido).
  * **ConcreteObservers:**
    * `PantallaBarraSushi`: imprime los combos y productos a preparar en `EstadoPreparacion` y ordena detener preparación en `EstadoCancelado`.
    * `PantallaDespachador`: solicita repartidor en `EstadoPreparacion`, muestra total a cobrar en `EstadoDespachado` y libera repartidor en `EstadoCancelado`.
    * `SistemaCaja`: registra el evento en consola y lo persiste en `auditoria.log` en modo *append-only* (`StandardOpenOption.CREATE, StandardOpenOption.APPEND`) dentro de un método `synchronized` con fecha y hora (`yyyy-MM-dd HH:mm:ss`).
    * `PedidoController`: reenvía la alerta `"El pedido #X cambió a <ESTADO>."` a `IVista`, manteniendo a `Pedido` totalmente desacoplado de las vistas.

```mermaid
classDiagram
    class Pedido {
        <<Subject>>
        -observers: List~PedidoObserver~
        +suscribir(o: PedidoObserver) void
        +desuscribir(o: PedidoObserver) void
        +notificarObservers() void
    }
    class PedidoObserver {
        <<interface>>
        +actualizar(p: Pedido) void
    }
    class PantallaBarraSushi
    class PantallaDespachador
    class SistemaCaja {
        -ARCHIVO_AUDITORIA: String = "auditoria.log"
        -registrarEnAuditoria(mensaje: String) void
    }
    class PedidoController

    Pedido --> "0..*" PedidoObserver : notifica
    PantallaBarraSushi ..|> PedidoObserver
    PantallaDespachador ..|> PedidoObserver
    SistemaCaja ..|> PedidoObserver
    PedidoController ..|> PedidoObserver
```

* **Relación con SOLID:** Cumple **OCP** (añadir un nuevo observador, como notificaciones por WhatsApp, no toca `Pedido`), **DIP** (`Pedido` depende exclusivamente de `PedidoObserver`) y **SRP** (cada observador decide su propia reacción ante cada estado).
* **Ventajas y desventajas:**
  * *Ventajas:* Bajo acoplamiento uno-a-muchos, suscripción/desuscripción dinámica (utilizada en `PedidoController.nuevoPedido()` para evitar *listeners* huérfanos en pedidos cerrados) y trazabilidad automática en `auditoria.log`.
  * *Desventajas:* La notificación es síncrona (si un observador falla o tarda, afecta la cadena) y requiere desuscribir explícitamente para evitar fugas de memoria.

---

### 2.6. Command *(Comportamiento)*

* **Problema real:** El operador necesita poder deshacer (*Undo*) la última adición de un rollo o combo en caso de error al tomar el pedido, siempre que el pedido siga en `RECIBIDO` y no haya sido pagado.
* **Alternativa descartada:**
  * *Memento:* Guardar instantáneas completas del estado de `Pedido` en cada inserción consume más memoria y añade complejidad innecesaria cuando las acciones son puntuales y reversibles.
  * *Manejo directo de listas en el controlador:* Acoplaría `PedidoController` a la estructura interna de listas de `Pedido` e impediría extender el historial con nuevas operaciones reversibles.
* **Roles en el código:**
  * **Command (`Comando`):** Interfaz con `ejecutar()` y `deshacer()`.
  * **ConcreteCommand (`ComandoAgregarProducto`):** Encapsula el `Pedido` receptor, el `Producto` agregado y una bandera `ejecutado` que previene ejecuciones duplicadas o reversiones inválidas. `ejecutar()` invoca `pedido.agregarProducto(producto)` y `deshacer()` invoca `pedido.removerProducto(producto)`.
  * **Invoker (`HistorialComandos`):** Mantiene una pila LIFO (`Stack<Comando>`) con `guardarComando(Comando)` (ejecuta el comando y solo lo apila si no lanza excepción), `deshacerUltimo()`, `hayComandosParaDeshacer()`, `getCantidadComandos()` y `limpiar()`.
  * **Receiver (`Pedido`):** Ejecuta `agregarProducto(Producto)` y `removerProducto(Producto)` (elimina la última ocurrencia comparando por referencia `==` para revertir exactamente la instancia agregada).
  * **Client (`PedidoController`):** Crea los comandos en `agregarProducto(Producto)` y dispara la reversión en `deshacerUltimaAccion()`.

```mermaid
classDiagram
    class PedidoController {
        <<Client>>
        -historial: HistorialComandos
        +agregarProducto(p: Producto) void
        +deshacerUltimaAccion() void
    }
    class HistorialComandos {
        <<Invoker>>
        -historial: Stack~Comando~
        +guardarComando(c: Comando) void
        +deshacerUltimo() boolean
        +limpiar() void
    }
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
    class Pedido {
        <<Receiver>>
        +agregarProducto(p: Producto) void
        +removerProducto(p: Producto) boolean
    }
    PedidoController --> HistorialComandos : usa
    PedidoController ..> ComandoAgregarProducto : crea
    HistorialComandos --> "0..*" Comando : apila
    ComandoAgregarProducto ..|> Comando
    ComandoAgregarProducto --> Pedido : opera sobre
```

* **Relación con SOLID:** Cumple **SRP** (separa el invocador del historial de la lógica de cada acción), **OCP** (agregar nuevos comandos como *QuitarProducto* o implementar una segunda pila de *Redo* no obliga a modificar `ComandoAgregarProducto`) y **DIP** (`HistorialComandos` solo depende de `Comando`).
* **Ventajas y desventajas:**
  * *Ventajas:* Habilita `Undo` seguro (sin apilar comandos fallidos) y desacopla al controlador de los detalles de reversión.
  * *Desventajas:* Cada nueva operación reversible requiere una clase concreta adicional.

---

## 3. Resumen de Interacción entre Patrones

| Patrón | Categoría | Problema que resuelve en DomiJapanX | Clases principales | Principios SOLID |
| :--- | :--- | :--- | :--- | :--- |
| **Builder** | Creacional | Ensamblar el combo *Bento Box* paso a paso y validar que esté completo | `Combo`, `ComboBuilder`, `BentoBoxBuilder`, `DirectorArmado` | SRP, OCP, DIP |
| **Decorator** | Estructural | Combinar y repetir adiciones (*Tempura*, *Salsa de Anguila*) sin explosión de subclases | `Producto`, `RolloMakiBase`, `AdicionDecorator`, `ToppingTempura`, `ExtraSalsaAnguila` | OCP, SRP, LSP |
| **Strategy** | Comportamiento | Intercambiar políticas de descuento (*Sin descuento* / *Hora Feliz -10%*) en vivo | `Pedido`, `DescuentoStrategy`, `SinDescuento`, `DescuentoHoraFelizSushi` | OCP, SRP, DIP |
| **State** | Comportamiento | Controlar transiciones y bloqueos del ciclo de vida del pedido sin `if/switch` | `Pedido`, `EstadoPedido`, `EstadoRecibido`, `EstadoPreparacion`, `EstadoDespachado`, `EstadoCancelado` | SRP, OCP, LSP |
| **Observer** | Comportamiento | Notificar automáticamente cambios de estado a pantallas, auditoría (`auditoria.log`) y vista | `Pedido`, `PedidoObserver`, `PantallaBarraSushi`, `PantallaDespachador`, `SistemaCaja`, `PedidoController