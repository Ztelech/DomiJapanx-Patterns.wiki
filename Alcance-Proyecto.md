# Alcance del Proyecto

Implementamos **DomiJapanX**, un sistema integral de gestión de pedidos en Java para una **cocina oculta de sushi**, diseñado bajo la arquitectura **Modelo-Vista-Controlador (MVC)** para soportar tanto una interfaz de consola como una interfaz gráfica en Swing sobre el mismo núcleo de negocio.

### Funcionalidades incluidas en esta entrega
* **Personalización dinámica de productos (Decorator):** Creación de rollos maki base con adiciones opcionales (como *Topping Tempura* y *Extra Salsa de Anguila*) que modifican el precio y la descripción en tiempo real.
* **Ensamblaje de combos paso a paso (Builder):** Construcción validada de combos complejos (como el *Bento Box*: plato principal, bebida y acompañamiento) antes de integrarlos al pedido.
* **Promociones y cálculo de totales (Strategy):** Aplicación intercambiable de reglas de descuento (como *Hora Feliz Sushi -10%* o *Sin Descuento*) sin alterar la lógica central del pedido.
* **Ciclo de vida del pedido (State):** Control estricto de transiciones válidas entre estados (`RECIBIDO`, `EN PREPARACIÓN`, `DESPACHADO` y `CANCELADO`), bloqueando modificaciones o cancelaciones ilegales según la etapa.
* **Historial y reversión de acciones (Command):** Encapsulación de operaciones sobre el pedido para permitir deshacer (*Undo*) adiciones erróneas mientras el pedido siga abierto.
* **Notificaciones automáticas en tiempo real (Observer):** Aviso desacoplado a las pantallas operativas (**Barra de Sushi**, **Despachador**, **Sistema de Caja** y la interfaz activa) ante cada cambio de estado.
* **Operación continua y facturación simulada:** Creación secuencial de múltiples pedidos (`#1`, `#2`, `#3`...), selección de método de pago simulado y emisión de factura detallada.

### Fuera del Alcance
Con el fin de priorizar la calidad arquitectónica del núcleo operativo, la separación estricta en MVC, las 53 pruebas unitarias y las seis áreas de variación donde se aplican los patrones de diseño, se dejaron fuera de esta entrega los siguientes módulos contemplados en el análisis general:
* **Pasarelas de pago reales:** Los métodos de pago (efectivo, tarjeta, transferencia) se manejan de forma simulada para la emisión de factura.
* **Autenticación, registro de personal y control de accesos (Login/Roles):** No se implementa cifrado de credenciales ni inicio de sesión por usuario; las pantallas operativas de Barra de Sushi, Despachador y Caja se simulan mediante sus observadores dedicados.
* **Persistencia en base de datos y reportes históricos de cierre de caja:** Los pedidos y el historial de comandos operan en memoria durante la sesión activa, dejando la integración con base de datos y la exportación contable para una futura iteración.

---

**Declaración de uso de herramientas de IA:**  
Para el desarrollo de este proyecto se utilizó **Gemini** como apoyo en la traducción de diagramas UML a formato Mermaid y revisión de la documentación técnica, y **Claude Code** como apoyo en la estructuración de la interfaz gráfica Swing, pruebas unitarias y edición del video de sustentación. Todo el código, diseño y documentación fue revisado, validado y comprendido por los tres integrantes del equipo.

<br>
<div align="center">
  <p><b>Integrantes del Equipo</b></p>
  <p>@Ztelech - Jeff Kenneth Maldonado Algarra | jeffk-maldonadoa@unilibre.edu.co</p>
  <p>@danielsebastianlinares87 - Daniel Sebastián Linares Martinez | danielsebastianlinares87@gmail.com</p>
  <p>@Brendam16 - Brenda Madeline Martinez Enriquez | brendam-martineze@unilibre.edu.co</p>
</div>