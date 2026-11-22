# Problemas en concreto a resolver

El propio contexto de la cocina oculta de DomiJapanX y sus posibilidades deja incógnitas y distintos problemas técnicos a resolver para que la pagina se vea en su mejor estado funcional posible y acomodándose en lo requerido para este.

## Builder: 
En nuestra cocina oculta de sushi al momento de armar un combo se pueden seleccionar varias cosas como el plato principal, la bebida y el acompañamiento, al momento de instanciar el objeto al mismo tiempo pueden llegar a confundirse el orden de los elementos o crear nuevos combos incompletos antes de enviarlas a la cocina.

## Command:
Al tomar órdenes en tiempo real en la caja o en la interfaz gráfica, es muy común cometer errores humanos (como agregar un rollo o combo equivocado al pedido). Si la vista o el controlador modificaran directamente la lista de productos del pedido, no existiría una forma limpia de registrar qué acción se hizo ni cómo revertirla. Se necesitaba encapsular cada operación como un objeto independiente para poder mantener un historial y ofrecer la función de "Deshacer" sin ensuciar la lógica del pedido.

## Decorator: 
Se utiliza cuando el cliente quiere personalizar sus sushis adicionándoles salsas o toppings al momento de pedir, ya que crear una nueva clase para cada posible combinación haría que el sistema creciera de forma exponencial y descontrolada, volviendo difícil de mantener el programa.

## Observer: 
En la propia dinámica del tipo de negocio, cuando un pedido alterna entre distintos estados tales como un "Recibido" a  "Preparación " para finalizar con un "Despachado" o incluso la cancelación de este mismo es información crucial que la tenga todo el ambiente del restaurante para evitar fricciones en la logística interna de modo tal que debe de aparecer en pantalla estos cambios a diversas pantallas para que el ciclo de recepción, preparación y despacho, esto puede generar un problema en el código al momento de desarrollar estas "notificación" entre actores, haciendo que el núcleo del negocio quedaría fuertemente acoplado a las interfaces visuales.

## State:
En la operación diaria de DomiJapanX, un pedido atraviesa distintas etapas estrictas (RECIBIDO, EN PREPARACIÓN, DESPACHADO o CANCELADO). Cada etapa tiene reglas propias sobre qué está permitido hacer: por ejemplo, no se puede cancelar ni modificar un pedido que ya salió con el repartidor, ni avanzar un pedido cancelado. Si manejáramos esto con una variable de texto o un enum lleno de condicionales (if/else o switch) dentro de la clase Pedido, cada nueva regla o estado obligaría a modificar la lógica central y volvería el flujo propenso a errores.

## Strategy:
Por otro lado, la propia dinámica del restaurante también se enfrenta al reto de manejar los cobros y promociones. Si empezamos a meter descuentos por hora feliz, convenios o días festivos directamente en el código del pedido con un montón de condicionales (if/else), la cosa se vuelve un dolor de cabeza para mantener y el código del total se vuelve muy frágil ante cambios de tarifas.

# Descripción de patrones
## Builder
Es un patrón creacional que permite crear un objeto complejo paso a paso, separando por una parte la forma en que hace el armado y por otra el producto final, sirve cuando para un combo son elementos obligatorias y varios opcionales, así el producto final que es el combo se arma de manera ordenada hasta entregarlo completo.

## Command:
Es un patrón de comportamiento que convierte una solicitud o acción (como agregar un producto a un pedido) en un objeto independiente que contiene toda la información necesaria para ejecutarse. Al tratar las acciones como objetos, es posible guardarlas en una pila (historial), ejecutarlas en diferido y, lo más importante en nuestro caso, deshacerlas de manera segura.

## Decorator
Es un patrón estructural que permite agregar diferentes adiciones o características extra a los platos en forma de capas, envolviendo una sobre otra sin cambiar el producto original, así no hace falta crear una clase específica para cada combinación que pida el cliente, sino que puede sumar tantos extras como quiera al momento de pedir y se irán apilando uno sobre otro.

## Observer
El patrón Observer funciona prácticamente como el típico modelo de suscripciones, hace que un objeto principal al cual denominaremos como sujeto, mantenga una lista de objetos que dependen de este, estos objetos son los observadores, y estos reciben la información del cambio a la vez a partir de una interfaz (esta es el observer ), y esta misma interfaz evita que el sujeto sepa a quienes fueron entregados, ya que para el es irrelevante.

## State:
Es un patrón de comportamiento que permite que un objeto cambie su forma de actuar cuando cambia su estado interno, haciendo parecer que el objeto cambió de clase. En lugar de concentrar todas las validaciones en un solo lugar, cada estado posible se convierte en una clase independiente que sabe exactamente cómo responder a las acciones y hacia qué estado transicionar.

## Strategy
El patrón Strategy viene siendo como tener un menú de opciones intercambiables. Básicamente nos permite definir distintas formas de calcular algo (en este caso las fórmulas de descuento de DomiJapanX), meter cada una en su propia clase y poder cambiarlas al vuelo según lo que necesite el pedido en ese momento, todo esto sin que el pedido tenga que saber cómo se hace la matemática por dentro.

# Correspondencias entre clases del programa y patrones
En el caso de las correspondencias en el proyecto de parte del patrón Observer:
empezando con el sujeto en este caso es Pedido al contener la lista de observadores y el método de notificarObservers, a su vez el observer es PedidoObserver al ser una interfaz que define el método actualizar(Pedido p), y los observadores en concreto serian PantallaBarraSushi, PantallaDespachador, SistemaCaja y PedidoController que reaccionan a las notificaciones para mostrar alertas o actualizar la vista.

Para las correspondencias de parte del patrón Strategy:
tenemos al contexto que vuelve a ser el Pedido, ya que este guarda la estrategia a usar. La interfaz de la estrategia es DescuentoStrategy, y las estrategias en concreto que hacen el trabajo matemático serían DescuentoHoraFelizSushi y SinDescuento. Finalmente, el cliente que decide qué estrategia inyectarle al pedido para que funcione es el PedidoController.

Correspondencias entre las clases del programa y entre los roles del patrón Builder: 
Primero tenemos el Product que va a ser nuestro Combo que es el producto final ya armado y listo para entregar, Builder que es nuestro ComboBuilder que va a definir los pasos principales para armar cualquier combo, ConcreteBuilder como BentoBoxBuilder va a ejecutar el paso a paso del combo para después entragarlo terminado,  el Director como DirectorArmado es el que conoce todos los combos y sabe como va el orden para prepararlos y por último el Client que es el PedidoController es el que solicita que se  cree el combo cuando el cliente lo pide.

Correspondencias entre las clases del programa y entre los roles del patrón Decorator:
Para el rol Component tenemos Producto dentro del programa que funciona como representación de un plato base normal así como uno con sus adiciones, ConcreteComponent como RolloMakiBase que es el plato base sobre el que se adicionarán los extras, Decorator como AdicionDecorator es la base que permite envolver un producto para añadirle nuevas características, ConcreteDecorator como ExtraSalsaAnguila y ToppingTempura son las adiciones que suman su descripción y precio al plato final y Client como PedidoController es el que aplica las adiciones sobre el plato base cuando el cliente lo pide.

El rol de Context lo cumple la clase Pedido, que mantiene una referencia al estado actual y delega en él las acciones de avanzar o cancelar. La interfaz State es EstadoPedido, la cual define el contrato (avanzar(Pedido p), cancelar(Pedido p) y getNombre()). Los ConcreteState son EstadoRecibido, EstadoPreparacion, EstadoDespachado y EstadoCancelado, cada uno encargado de sus propias transiciones y restricciones. Finalmente, el Client es PedidoController, que invoca los cambios de estado desde la interfaz.

Correspondencias del patrón Command:
La interfaz Command es Comando, que define los métodos ejecutar() y deshacer(). El ConcreteCommand es ComandoAgregarProducto, que encapsula la referencia al pedido y al producto que se va a agregar o remover. El rol de Invoker lo cumple HistorialComandos, que administra la pila (Stack<Comando>) para guardar y revertir acciones. El Receiver es Pedido, sobre el cual recaen los cambios reales (agregarProducto y removerProducto), y el Client es PedidoController, que crea y dispara los comandos.

# ¿Pudo haberse usado otros?
Para el caso de las notificaciones, se consideró utilizar un enfoque de Polling (sondeo periódico), donde cada pantalla tuviera un temporizador consultando el estado del pedido cada ciertos segundos para ver si había cambiado. Se descartó porque consume recursos innecesarios procesando consultas repetitivas sin cambios y genera un ligero retraso (lag) en la actualización de la información, mientras que Observer notifica en tiempo real, solo cuando realmente ocurre una modificación.

Para el caso de los descuentos, se consideró usar herencia pura, tipo crear clases hijas como PedidoConDescuento o PedidoHoraFeliz. Se descartó de inmediato porque si el día de mañana se combinan promociones, tendríamos una cantidad ridícula de subclases, y además la herencia es muy rígida y no deja cambiar el tipo de descuento al vuelo si el cliente de repente presenta un cupón en la caja.

Para el armado de los combos, se consideró usar el patrón Abstract Factory para fabricar familias de productos (plato, bebida y acompañamiento). Se descartó porque entrega los elementos sueltos en un solo paso, mientras que el sistema necesitaba ensamblar un único Combo paso a paso antes de enviarlo a cocina.

Para personalizar los platos con adiciones, se consideró usar el patrón Composite para agrupar un sushi y sus extras bajo una misma estructura. Se descartó porque Composite está pensado para organizar jerarquías en árbol (como categorías de un menú), mientras que el sistema necesitaba envolver un plato individual capa por capa.

Se consideró usar un enum de estados acompañado de bloques switch o if/else dentro de los métodos avanzar() y cancelar() de la clase Pedido. Se descartó porque concentra toda la lógica de negocio en una sola clase; si el restaurante decide agregar un estado nuevo (como EN REPARTO o LISTO PARA RECOGER), habría que abrir y modificar múltiples condicionales, violando el principio Abierto/Cerrado y aumentando el riesgo de introducir fallos.

Se consideró usar el patrón Memento para guardar una "fotografía" completa del estado del Pedido cada vez que se agregaba un producto. Se descartó porque copiar listas completas de productos, combos y decoradores en cada clic consume más memoria de forma innecesaria, mientras que Command solo guarda la referencia puntual de la acción realizada (qué producto se agregó) y sabe exactamente cómo revertirla.

# Aplicación de Principios SOLID

## Aplicación SOLID en State:
Cumple con Responsabilidad Única (SRP) porque cada estado (EstadoRecibido, EstadoPreparacion, etc.) encapsula únicamente las reglas y transiciones de su etapa. Cumple con Abierto/Cerrado (OCP) ya que se pueden agregar nuevos estados creando clases nuevas sin tocar las existentes ni la clase Pedido, y con Sustitución de Liskov (LSP) e Inversión de Dependencias (DIP) porque Pedido depende únicamente de la interfaz EstadoPedido.


## S-Responsabilidad única:

Tanto en Observer como en Strategy se ve este principio muy claro en nuestro código. Cada pantalla (como PantallaBarraSushi) solo se encarga de mostrar su propia actualización, y cada descuento (como DescuentoHoraFelizSushi) solo hace su propia matemática. El pedido no se pone a hacer el trabajo visual ni matemático de los demás.

## Aplicación SOLID en Command:
Cumple con Responsabilidad Única (SRP) al separar la lógica de quién solicita la acción (PedidoController), quién la registra (HistorialComandos) y quién la ejecuta (Pedido). Cumple con Abierto/Cerrado (OCP) porque permite crear nuevos comandos (por ejemplo, ComandoAplicarDescuento o ComandoRemoverProducto) sin modificar HistorialComandos, y con Inversión de Dependencias (DIP) porque el historial depende únicamente de la abstracción Comando.

## O—Abierto/Cerrado:

El código de DomiJapanX quedó súper abierto a extensión pero cerrado a modificación. Si mañana el restaurante quiere poner una nueva pantalla para los motorizados, o sacar un descuento especial por el "Día de la Madre", solo creamos clases nuevas que implementen las interfaces. No hay que tocar ni una línea del núcleo de la clase Pedido para que estas cosas nuevas funcionen.

## L—Sustitución de Liskov:

Cualquier clase concreta que hayamos creado puede reemplazar a su interfaz base sin romper el programa. Es decir, el pedido funciona igual de bien si le pasamos un DescuentoHoraFelizSushi o un SinDescuento; el sistema no colapsa porque ambas respetan al pie de la letra el contrato de DescuentoStrategy.

## I—Segregación de Interfaces:

Las interfaces que usamos son muy específicas y no obligan a ninguna clase a implementar cosas que no usan. PedidoObserver solo pide el método actualizar(), y DescuentoStrategy solo pide aplicarDescuento(). Nada de interfaces gigantes con métodos basura.

## D—Inversión de Dependencias:

El núcleo de nuestro negocio (la clase Pedido) no depende de cosas concretas, sino de abstracciones. Pedido no sabe qué es una "PantallaCaja" ni un "DescuentoHoraFeliz", él solo interactúa con las interfaces PedidoObserver y DescuentoStrategy, haciendo que el sistema sea muy flexible a cambios.

## Aplicación SOLID en Builder
Cumple en primer lugar con Single Responsability al separar la lógica de armado  de los datos propios del combo, cumple también con Open/Closed ya que permite crear nuevos tipos de combos sin cambiar los que ya estaban.

## Aplicación SOLID en Decorator
Cumple con Open/Closed  al permitir agregar nuevas adiciones sin tocar los platos base, con Single Responsability porque cada adición solo calcula su propio costo y nombre, y con Liskov Substitution porque un plato con extras puede usarse en cualquier parte del sistema igual que un plato normal.


# Ventajas y limitaciones del programa prototipo y propuestas a futuro
## Ventajas y desventajas:

el uso de los 6 patrones en conjunto permite tener una gran variedad de ventajas gracias a las facilitaciones técnicas de los mismo tales como:
Desacopla completamente el modelo de la vista. Permite añadir nuevas pantallas (como un monitor para los repartidores motorizados) sin tener que tocar ni una línea de código de la clase Pedido. De igual forma, el Strategy quita todos esos if/else gigantes a la hora de cobrar y hace que meter nuevas promociones estacionales sea súper seguro y rápido.

## Ventaja Observer: 
La principal ventaja es que desacopla completamente el modelo de la vista. Esto nos permite añadir nuevas pantallas, como podria ser un monitor para los repartidores motorizados, sin tener que tocar ni una linea de codigo de la clase Pedido. Ademas, notifica a las pantallas en tiempo real solo cuando realmente ocurre una modificacion, evitando el consumo innecesario de recursos y procesamiento que tendria un sistema que este consultando los cambios a cada rato.

## Desventaja Observer:
Si las actualizaciones de estado llegan a ser demasiado frecuentes o hay una cantidad excesiva de observadores suscritos a un mismo pedido, se podria generar un impacto en el rendimiento al tener que ejecutar todas las actualizaciones en cascada. Tambien, al estar las notificaciones tan desacopladas, a veces resulta un poco mas dificil rastrear el flujo exacto de ejecucion a la hora de depurar errores, ya que el pedido lanza el aviso a ciegas sin saber que clases lo estan recibiendo.

## Desventaja Strategy:
Su mayor beneficio es que elimina por completo todos los bloques condicionales if/else gigantes a la hora de calcular el subtotal y cobrar. Esto hace que meter nuevas promociones estacionales sea un proceso super seguro y rapido, ya que cada formula matematica queda totalmente aislada en su propio archivo, evitando que un simple error de tipeo en un descuento nuevo termine rompiendo las facturas del resto del sistema.

## Desventaja Strategy:
El cliente, que en nuestro caso viene siendo el controlador, esta obligado a conocer las diferentes estrategias que existen para saber cual de todas asignarle al pedido en el momento adecuado, lo que le traslada una responsabilidad extra de eleccion. Por otro lado, esto inevitablemente incrementa la cantidad de clases en el proyecto por cada nueva promocion o tarifa que el restaurante quiera inventarse, lo que termina engrosando la estructura general del codigo.

## Ventaja Builder: 
Permite armar paquetes (combos) complejos de forma ordenada, evita errores al combinar elementos y garantiza que el combo siempre salga completo.

## Desventaja Builder: 
Requiere crear varias clases e interfaces adicionales, lo que hace que la estructura inicial sea un poco más extensa. 

## Ventaja Decorator: 
Evita tener muchas clases por cada combinación del menú, permite combinar o repetir adiciones fácilmente y mantiene un trato uniforme para cualquier plato.

## Desventaja Decorator: 
Cuando se agregan muchas adiciones juntas, se generan varias capas envueltas una dentro de otra, lo que puede hacer un poco más complejo rastrear errores.

## Ventaja State:
Elimina condicionales complejos en la clase Pedido, hace explícitas las reglas de transición del negocio (evitando estados ilegales como cancelar un pedido ya despachado) y facilita probar cada estado de forma aislada.

## Desventaja State:
Aumenta la cantidad de clases pequeñas en el proyecto; si el flujo tuviera muy pocos estados que nunca cambian, podría resultar excesivo.

## Ventaja Command:
Desacopla la interfaz de usuario de las operaciones del modelo y habilita funcionalidades avanzadas como deshacer (Undo), historial de auditoría o colas de ejecución de manera limpia.

## Desventaja Command:
Por cada nueva operación reversible que se quiera soportar, es necesario crear una clase concreta adicional que implemente Comando.

## Limitaciones y propuestas a futuro:
Meter tanto patrón de diseño junto hace que el código tenga muchísimas más clases (interfaces, comandos, estados, estrategias) de las que tendría un código novato, lo que puede alargar un poco la curva de aprendizaje si entra un desarrollador nuevo al proyecto. A futuro, se propone implementar la persistencia en una base de datos real para guardar los historiales y agregar un módulo de login para conectar directamente los roles con las pantallas de Observer.

# Conclusiones
Qué se aprendió:
Durante el desarrollo de DomiJapanX comprendimos que los patrones de diseño no son estructuras teóricas aisladas, sino herramientas prácticas que trabajan en conjunto para mantener el código mantenible. Ver cómo State dispara notificaciones a través de Observer, mientras Command controla las modificaciones sobre productos armados con Builder y Decorator, demostró el valor real de programar contra interfaces y aplicar los principios SOLID. Asimismo, separar el núcleo del negocio mediante MVC nos permitió conectar tanto una vista de consola como una interfaz gráfica en Swing reutilizando exactamente la misma lógica y pasando las 53 pruebas unitarias.

Qué se cambiaría del diseño:
Si tuviéramos que iterar una segunda versión del proyecto, haríamos tres mejoras concretas:

Ampliar el patrón Command: Actualmente solo las adiciones de productos pasan por comandos reversibles; extenderíamos el patrón para que también se pueda deshacer el cambio de descuentos o incluso soportar una pila de rehacer (Redo).

Desacoplar el método de pago con Strategy: Así como los descuentos usan Strategy, modelaríamos los medios de pago (efectivo, tarjeta, transferencia) como estrategias independientes si en el futuro cada uno llegara a tener recargos o validaciones distintas.

Persistencia y roles reales: Integrar una base de datos ligera y un módulo de autenticación para enlazar los casos de uso administrativos (cierre de caja histórico y control de usuarios) con el núcleo operativo ya construido.
