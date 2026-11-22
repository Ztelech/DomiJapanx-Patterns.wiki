# Problemas en concreto a resolver

El propio contexto de la cocina oculta de DomiJapanX y sus posibilidades deja incógnitas y distintos problemas técnicos a resolver para que la pagina se vea en su mejor estado funcional posible y acomodándose en lo requerido para este.

En la propia dinámica del tipo de negocio, cuando un pedido alterna entre distintos estados tales como un "Recibido" a  "Preparación " para finalizar con un "Despachado" o incluso la cancelación de este mismo es información crucial que la tenga todo el ambiente del restaurante para evitar fricciones en la logística interna de modo tal que debe de aparecer en pantalla estos cambios a diversas pantallas para que el ciclo de recepción, preparación y despacho, esto puede generar un problema en el código al momento de desarrollar estas "notificación" entre actores, haciendo que el núcleo del negocio quedaría fuertemente acoplado a las interfaces visuales.

Por otro lado, la propia dinámica del restaurante también se enfrenta al reto de manejar los cobros y promociones. Si empezamos a meter descuentos por hora feliz, convenios o días festivos directamente en el código del pedido con un montón de condicionales (if/else), la cosa se vuelve un dolor de cabeza para mantener y el código del total se vuelve muy frágil ante cambios de tarifas.

## Builder: 
En nuestra cocina oculta de sushi al momento de armar un combo se pueden seleccionar varias cosas como el plato principal, la bebida y el acompañamiento, al momento de instanciar el objeto al mismo tiempo pueden llegar a confundirse el orden de los elementos o crear nuevos combos incompletos antes de enviarlas a la cocina.

## Decorator: 
Se utiliza cuando el cliente quiere personalizar sus sushis adicionándoles salsas o toppings al momento de pedir, ya que crear una nueva clase para cada posible combinación haría que el sistema creciera de forma exponencial y descontrolada, volviendo difícil de mantener el programa.


# Descripción de patrones
## Observer

El patrón Observer funciona prácticamente como el típico modelo de suscripciones, hace que un objeto principal al cual denominaremos como sujeto, mantenga una lista de objetos que dependen de este, estos objetos son los observadores, y estos reciben la información del cambio a la vez a partir de una interfaz (esta es el observer ), y esta misma interfaz evita que el sujeto sepa a quienes fueron entregados, ya que para el es irrelevante.

## Strategy
El patrón Strategy viene siendo como tener un menú de opciones intercambiables. Básicamente nos permite definir distintas formas de calcular algo (en este caso las fórmulas de descuento de DomiJapanX), meter cada una en su propia clase y poder cambiarlas al vuelo según lo que necesite el pedido en ese momento, todo esto sin que el pedido tenga que saber cómo se hace la matemática por dentro.

## Builder
Es un patrón creacional que permite crear un objeto complejo paso a paso, separando por una parte la forma en que hace el armado y por otra el producto final, sirve cuando para un combo son elementos obligatorias y varios opcionales, así el producto final que es el combo se arma de manera ordenada hasta entregarlo completo.

## Decorator
Es un patrón estructural que permite agregar diferentes adiciones o características extra a los platos en forma de capas, envolviendo una sobre otra sin cambiar el producto original, así no hace falta crear una clase específica para cada combinación que pida el cliente, sino que puede sumar tantos extras como quiera al momento de pedir y se irán apilando uno sobre otro.


# Correspondencias entre clases del programa y patrones
En el caso de las correspondencias en el proyecto de parte del patrón Observer:
empezando con el sujeto en este caso es Pedido al contener la lista de observadores y el método de notificarObservers, a su vez el observer es PedidoObserver al ser una interfaz que define el método actualizar(Pedido p), y los observadores en concreto serian PantallaBarraSushi, PantallaDespachador, SistemaCaja y PedidoController que reaccionan a las notificaciones para mostrar alertas o actualizar la vista.

Para las correspondencias de parte del patrón Strategy:
tenemos al contexto que vuelve a ser el Pedido, ya que este guarda la estrategia a usar. La interfaz de la estrategia es DescuentoStrategy, y las estrategias en concreto que hacen el trabajo matemático serían DescuentoHoraFelizSushi y SinDescuento. Finalmente, el cliente que decide qué estrategia inyectarle al pedido para que funcione es el PedidoController.

Correspondencias entre las clases del programa y entre los roles del patrón Builder: 
Primero tenemos el Product que va a ser nuestro Combo que es el producto final ya armado y listo para entregar, Builder que es nuestro ComboBuilder que va a definir los pasos principales para armar cualquier combo, ConcreteBuilder como BentoBoxBuilder va a ejecutar el paso a paso del combo para después entragarlo terminado,  el Director como DirectorArmado es el que conoce todos los combos y sabe como va el orden para prepararlos y por último el Client que es el PedidoController es el que solicita que se  cree el combo cuando el cliente lo pide.

Correspondencias entre las clases del programa y entre los roles del patrón Decorator:
Para el rol Component tenemos Producto dentro del programa que funciona como representación de un plato base normal así como uno con sus adiciones, ConcreteComponent como RolloMakiBase que es el plato base sobre el que se adicionarán los extras, Decorator como AdicionDecorator es la base que permite envolver un producto para añadirle nuevas características, ConcreteDecorator como ExtraSalsaAnguila y ToppingTempura son las adiciones que suman su descripción y precio al plato final y Client como PedidoController es el que aplica las adiciones sobre el plato base cuando el cliente lo pide.


# ¿Pudo haberse usado otros?
Para el caso de las notificaciones, se consideró utilizar un enfoque de Polling (sondeo periódico), donde cada pantalla tuviera un temporizador consultando el estado del pedido cada ciertos segundos para ver si había cambiado. Se descartó porque consume recursos innecesarios procesando consultas repetitivas sin cambios y genera un ligero retraso (lag) en la actualización de la información, mientras que Observer notifica en tiempo real, solo cuando realmente ocurre una modificación.

Para el caso de los descuentos, se consideró usar herencia pura, tipo crear clases hijas como PedidoConDescuento o PedidoHoraFeliz. Se descartó de inmediato porque si el día de mañana se combinan promociones, tendríamos una cantidad ridícula de subclases, y además la herencia es muy rígida y no deja cambiar el tipo de descuento al vuelo si el cliente de repente presenta un cupón en la caja.

Para el armado de los combos, se consideró usar el patrón Abstract Factory para fabricar familias de productos (plato, bebida y acompañamiento). Se descartó porque entrega los elementos sueltos en un solo paso, mientras que el sistema necesitaba ensamblar un único Combo paso a paso antes de enviarlo a cocina.

Para personalizar los platos con adiciones, se consideró usar el patrón Composite para agrupar un sushi y sus extras bajo una misma estructura. Se descartó porque Composite está pensado para organizar jerarquías en árbol (como categorías de un menú), mientras que el sistema necesitaba envolver un plato individual capa por capa.

# Aplicación de Principios SOLID
## S-Responsabilidad única:

Tanto en Observer como en Strategy se ve este principio muy claro en nuestro código. Cada pantalla (como PantallaBarraSushi) solo se encarga de mostrar su propia actualización, y cada descuento (como DescuentoHoraFelizSushi) solo hace su propia matemática. El pedido no se pone a hacer el trabajo visual ni matemático de los demás.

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
## Ventajas:

el uso de los 6 patrones en conjunto permite tener una gran variedad de ventajas gracias a las facilitaciones técnicas de los mismo tales como:
Desacopla completamente el modelo de la vista. Permite añadir nuevas pantallas (como un monitor para los repartidores motorizados) sin tener que tocar ni una línea de código de la clase Pedido. De igual forma, el Strategy quita todos esos if/else gigantes a la hora de cobrar y hace que meter nuevas promociones estacionales sea súper seguro y rápido.

## Ventaja Builder: 
Permite armar paquetes (combos) complejos de forma ordenada, evita errores al combinar elementos y garantiza que el combo siempre salga completo.

## Desventaja Builder: 
Requiere crear varias clases e interfaces adicionales, lo que hace que la estructura inicial sea un poco más extensa. 

## Ventaja Decorator: 
Evita tener muchas clases por cada combinación del menú, permite combinar o repetir adiciones fácilmente y mantiene un trato uniforme para cualquier plato.

## Desventaja Decorator: 
Cuando se agregan muchas adiciones juntas, se generan varias capas envueltas una dentro de otra, lo que puede hacer un poco más complejo rastrear errores.

## Limitaciones y propuestas a futuro:
Meter tanto patrón de diseño junto hace que el código tenga muchísimas más clases (interfaces, comandos, estados, estrategias) de las que tendría un código novato, lo que puede alargar un poco la curva de aprendizaje si entra un desarrollador nuevo al proyecto. A futuro, se propone implementar la persistencia en una base de datos real para guardar los historiales y agregar un módulo de login para conectar directamente los roles con las pantallas de Observer.