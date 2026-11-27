# Patrones de Diseño Implementados y Justificación Técnica

## 1. Arquitectura MVC y Núcleo Compartido

El sistema DomiJapanX (Cocina Oculta) separa responsabilidades mediante el patrón arquitectónico Modelo–Vista–Controlador (MVC), permitiendo operar dos interfaces distintas (Consola y Swing GUI) sobre exactamente la misma lógica de negocio:

- **Raíz de composición (Main):** Centraliza la carta de rollos (California $8.00, Philadelphia $9.50, Dragón $10.00, Kappa $6.00) y los métodos de pago (Efectivo, Tarjeta de Crédito/Débito, Nequi / Transferencia). Ensambla el modelo, la vista y el controlador, y conecta los eventos de usuario mediante la clase puente AccionesControlador (que implementa ConsolaView.Acciones y GuiView.Acciones).
- **Vistas (vista):** ConsolaView y GuiView implementan el contrato IVista (mostrarMenu(), mostrarDetallePedido(Pedido), mostrarAlertaNotificacion(String) y mostrarFactura(Pedido, String)), reutilizando la clase de utilidad package-private FormatoPedido. Ninguna vista contiene reglas de negocio ni referencia directa al controlador.
- **Controlador (controlador):** PedidoController coordina la creación de productos, la pila de comandos (HistorialComandos), el pago simulado (pagarPedido), el reinicio de pedidos (nuevoPedido) y actúa como PedidoObserver para reenviar notificaciones de estado a la vista sin romper el desacoplamiento MVC.
- **Modelo (modelo):** Pedido es el núcleo del dominio y articula cuatro roles simultáneos: Contexto (State), Subject (Observer), Receptor (Command) y Contexto de cálculo (Strategy).

---

## 2. Catálogo de los 6 Patrones Implementados

### 2.1. Builder *(Creacional)*

- **Roles en el código:**
  - **Product (Combo):** Implementa Producto para tratarse igual que cualquier artículo del pedido. Sus setters (setPlatoPrincipal, setBebida, setAcompanamiento) son package-private (solo accesibles desde modelo), garantizando inmutabilidad externa. Calcula su precio sumando las tres partes y valida integridad con estaCompleto().
  - **Builder (ComboBuilder):** Interfaz que define los pasos buildPlato(), buildBebida(), buildAcompanamiento() y getCombo().
  - **ConcreteBuilder (BentoBoxBuilder):** Construye el "Bento Box" integrando un RolloMakiBase("Philadelphia", 9.50) envuelto en ToppingTempura (+$2.00), más dos instancias de la clase anidada privada ArticuloSimple ("Té Verde" $2.50 y "Sopa Miso" $3.00), para un total de $17.00. En getCombo() valida estaCompleto() (lanza IllegalStateException si falta un paso) y llama a reiniciar().
  - **Director (DirectorArmado):** Fija el orden exacto de armado en armarCombo() y permite cambiar de builder en caliente con setBuilder(ComboBuilder).
  - **Client (PedidoController.crearComboBentoBox()):** Instancia new DirectorArmado(new BentoBoxBuilder()) y solicita armarCombo().

#### Métodos clave del patrón en el código
```java
// DirectorArmado.java — Fija el orden exacto de construcción
public Combo armarCombo() {
    builder.buildPlato();
    builder.buildBebida();
    builder.buildAcompanamiento();
    return builder.getCombo();
}

// BentoBoxBuilder.java — Arma el plato (con Decorator) y valida integridad
@Override
public void buildPlato() {
    Producto plato = new ToppingTempura(new RolloMakiBase("Philadelphia", 9.50));
    combo.setPlatoPrincipal(plato);
}

@Override
public Combo getCombo() {
    if (!combo.estaCompleto()) {
        throw new IllegalStateException("El combo está incompleto.");
    }
    Combo resultado = combo;
    reiniciar();
    return resultado;
}
```

---

### 2.2. Decorator *(Estructural)*

- **Roles en el código:**
  - **Component (Producto):** Interfaz común con getDescripcion() y getPrecio().
  - **ConcreteComponent (RolloMakiBase):** Representa el rollo sin adiciones (nombre, precioBase), validando nombre no vacío y precio no negativo.
  - **Decorator (AdicionDecorator):** Clase abstracta que implementa Producto, guarda private final Producto productoEnvuelto y delega getDescripcion() y getPrecio().
  - **ConcreteDecorators:**
    - ToppingTempura: suma $2.00 y concatena " + Topping Tempura".
    - ExtraSalsaAnguila: suma $1.50 y concatena " + Extra Salsa de Anguila".
  - **Client:** PedidoController.crearRolloMaki(...) (envuelve el rollo según las selecciones del usuario) y BentoBoxBuilder.buildPlato().

#### Métodos clave del patrón en el código
```java
// AdicionDecorator.java — Envuelve un Producto y delega su comportamiento
public abstract class AdicionDecorator implements Producto {
    private final Producto productoEnvuelto;

    @Override
    public String getDescripcion() { return productoEnvuelto.getDescripcion(); }

    @Override
    public double getPrecio() { return productoEnvuelto.getPrecio(); }
}

// ExtraSalsaAnguila.java — Añade costo y descripción sobre la capa anterior
public class ExtraSalsaAnguila extends AdicionDecorator {
    @Override
    public String getDescripcion() { return super.getDescripcion() + " + Extra Salsa de Anguila"; }

    @Override
    public double getPrecio() { return super.getPrecio() + 1.50; }
}
```

---

### 2.3. Strategy *(Comportamiento)*

- **Roles en el código:**
  - **Strategy (DescuentoStrategy):** Interfaz con double aplicarDescuento(double subtotal).
  - **ConcreteStrategies:**
    - SinDescuento: retorna el subtotal sin cambios (actúa como estrategia por defecto en Pedido para evitar comprobaciones de null).
    - DescuentoHoraFelizSushi: aplica un porcentaje configurable (por defecto 10.0%), validando rango 0–100 y subtotal >= 0.
  - **Context (Pedido):** Almacena private DescuentoStrategy descuento = new SinDescuento(), permite intercambiarlo mediante setDescuento(DescuentoStrategy) y delega en calcularTotal() → descuento.aplicarDescuento(calcularSubtotal()) (además de calcularAhorro()).
  - **Client:** Main.AccionesControlador.cambiarHoraFeliz(boolean) y PedidoController.aplicarDescuento(DescuentoStrategy).

#### Métodos clave del patrón en el código
```java
// Pedido.java — Delega el cálculo sin condicionales if/else
public void setDescuento(DescuentoStrategy descuento) {
    this.descuento = Objects.requireNonNull(descuento);
}

public double calcularTotal() {
    return descuento.aplicarDescuento(calcularSubtotal());
}

// DescuentoHoraFelizSushi.java — Estrategia concreta (-10%)
@Override
public double aplicarDescuento(double subtotal) {
    return subtotal - (subtotal * porcentaje / 100.0);
}
```

---

### 2.4. State *(Comportamiento)*

- **Roles en el código:**
  - **Context (Pedido):** Arranca en new EstadoRecibido(), delega avanzar() a estado.avanzar(this) y cancelar() a estado.cancelar(this). Su método setEstado(EstadoPedido) es *package-private* (solo los estados del paquete modelo cambian la etapa) y dispara automáticamente notificarObservers(). Además, permiteModificaciones() restringe cambios de productos a EstadoRecibido.
  - **State (EstadoPedido):** Interfaz con avanzar(Pedido p), cancelar(Pedido p) y getNombre().
  - **ConcreteStates:**
    - EstadoRecibido ("RECIBIDO"): avanzar() → EstadoPreparacion; cancelar() → EstadoCancelado.
    - EstadoPreparacion ("EN PREPARACIÓN"): avanzar() → EstadoDespachado; cancelar() → EstadoCancelado.
    - EstadoDespachado ("DESPACHADO"): estado final; rechaza tanto avanzar() como cancelar() sin mutar el estado.
    - EstadoCancelado ("CANCELADO"): estado final; rechaza cualquier transición adicional.

#### Métodos clave del patrón en el código
```java
// Pedido.java — Delega transiciones al estado actual
public void avanzar() { estado.avanzar(this); }

void setEstado(EstadoPedido nuevoEstado) {
    this.estado = nuevoEstado;
    notificarObservers();
}

// EstadoPreparacion.java — Transición válida
@Override
public void avanzar(Pedido p) { p.setEstado(new EstadoDespachado()); }

// EstadoDespachado.java — Estado final: bloquea cambios
@Override
public void cancelar(Pedido p) { /* Acción rechazada: el estado no muta */ }
```

---

### 2.5. Observer *(Comportamiento)*

- **Roles en el código:**
  - **Subject (Pedido):** Gestiona List&lt;PedidoObserver&gt; observers mediante suscribir(PedidoObserver), desuscribir(PedidoObserver) y notificarObservers() (recorre una copia new ArrayList&lt;&gt;(observers) para prevenir ConcurrentModificationException). Solo notifica cuando cambia el estado en setEstado(...).
  - **Observer (PedidoObserver):** Interfaz con void actualizar(Pedido p) (modelo *Pull*: cada observador consulta los datos que necesita del pedido).
  - **ConcreteObservers:**
    - PantallaBarraSushi: imprime los combos y productos a preparar en EstadoPreparacion y ordena detener preparación en EstadoCancelado.
    - PantallaDespachador: solicita repartidor en EstadoPreparacion, muestra total a cobrar en EstadoDespachado y libera repartidor en EstadoCancelado.
    - SistemaCaja: registra el evento en consola y lo persiste en auditoria.log en modo *append-only* (StandardOpenOption.CREATE, StandardOpenOption.APPEND) dentro de un método synchronized con fecha y hora (yyyy-MM-dd HH:mm:ss).
    - PedidoController: reenvía la alerta "El pedido #X cambió a &lt;ESTADO&gt;." a IVista, manteniendo a Pedido totalmente desacoplado de las vistas.

#### Métodos clave del patrón en el código
```java
// Pedido.java — Notifica a todos los suscriptores sin conocer sus clases concretas
public void notificarObservers() {
    for (PedidoObserver observer : new ArrayList<>(observers)) {
        observer.actualizar(this);
    }
}

// PantallaBarraSushi.java — Reacciona según la etapa del pedido (Modelo Pull)
@Override
public void actualizar(Pedido p) {
    if (p.getEstado() instanceof EstadoPreparacion) {
        System.out.printf("[BARRA SUSHI] Preparar pedido #%d (%d artículos)%n",
                p.getId(), p.getCantidadArticulos());
    } else if (p.getEstado() instanceof EstadoCancelado) {
        System.out.printf("[BARRA SUSHI] Pedido #%d CANCELADO: detener.%n", p.getId());
    }
}
```

---

### 2.6. Command *(Comportamiento)*

- **Roles en el código:**
  - **Command (Comando):** Interfaz con ejecutar() y deshacer().
  - **ConcreteCommand (ComandoAgregarProducto):** Encapsula el Pedido receptor, el Producto agregado y una bandera ejecutado que previene ejecuciones duplicadas o reversiones inválidas. ejecutar() invoca pedido.agregarProducto(producto) y deshacer() invoca pedido.removerProducto(producto).
  - **Invoker (HistorialComandos):** Mantiene una pila LIFO (Stack&lt;Comando&gt;) con guardarComando(Comando) (ejecuta el comando y solo lo apila si no lanza excepción), deshacerUltimo(), hayComandosParaDeshacer(), getCantidadComandos() y limpiar().
  - **Receiver (Pedido):** Ejecuta agregarProducto(Producto) y removerProducto(Producto) (elimina la última ocurrencia comparando por referencia == para revertir exactamente la instancia agregada).
  - **Client (PedidoController):** Crea los comandos en agregarProducto(Producto) y dispara la reversión en deshacerUltimaAccion().

#### Métodos clave del patrón en el código
```java
// ComandoAgregarProducto.java — Encapsula la acción y su reversión
@Override
public void ejecutar() {
    pedido.agregarProducto(producto);
    ejecutado = true;
}

@Override
public void deshacer() {
    pedido.removerProducto(producto);
    ejecutado = false;
}

// HistorialComandos.java — Pila LIFO para deshacer (Undo)
public void guardarComando(Comando c) {
    c.ejecutar();
    historial.push(c);
}

public boolean deshacerUltimo() {
    if (historial.isEmpty()) return false;
    historial.pop().deshacer();
    return true;
}
```