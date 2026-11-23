Al asentarnos en el contexto de **DomiJapanX** (cocina oculta de sushi), es necesario definir los requerimientos funcionales que delimitan exactamente las operaciones que ejecuta el sistema implementado:

| RF | Requerimiento | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-01** | Gestión de múltiples pedidos | El software debe permitir la creación secuencial de múltiples pedidos independientes (`#1`, `#2`, `#3`...) con identificador único autogenerado. | Alta |
| **RF-02** | Visualización de la carta | El software debe mostrar la carta disponible de Rollos Maki, adiciones opcionales, combos y promociones vigentes tanto en consola como en interfaz gráfica. | Alta |
| **RF-03** | Personalización dinámica de platos | El software debe permitir agregar adiciones opcionales (como *Topping Tempura* y *Extra Salsa de Anguila*) a los rollos base, modificando dinámicamente su precio y descripción. | Alta |
| **RF-04** | Armado de combos paso a paso | El software debe permitir ensamblar combos estructurados (como el *Bento Box*: plato principal, bebida y acompañamiento) siguiendo una secuencia ordenada de pasos. | Alta |
| **RF-05** | Validación de integridad de combos | El software debe verificar que un combo cuente con todos sus componentes obligatorios completos antes de considerarlo válido dentro del pedido. | Alta |
| **RF-06** | Cálculo automático de totales | El software debe calcular y actualizar automáticamente el subtotal, el ahorro por descuento y el total final del pedido cada vez que se agrega o retira un artículo. | Alta |
| **RF-07** | Aplicación dinámica de promociones | El software debe permitir activar o desactivar estrategias de descuento intercambiables en tiempo real (como *Hora Feliz Sushi -10%* o *Sin Descuento*). | Media |
| **RF-08** | Reversión de acciones (Deshacer) | El software debe encapsular la adición de productos en un historial que permita deshacer (*Undo*) la última acción realizada mientras el pedido admita modificaciones. | Alta |
| **RF-09** | Control del ciclo de vida del pedido | El software debe gestionar las transiciones de estado del pedido (`RECIBIDO`, `EN PREPARACIÓN`, `DESPACHADO` y `CANCELADO`), bloqueando modificaciones o cancelaciones no permitidas según la etapa. | Alta |
| **RF-10** | Aviso automático por cambio de estado | El software debe notificar automáticamente a las pantallas operativas (**Barra de Sushi**, **Despachador**, **Sistema de Caja** y la interfaz activa) cada vez que cambie el estado de un pedido. | Alta |
| **RF-11** | Pago simulado y emisión de factura | El software debe permitir seleccionar un método de pago simulado (*Efectivo*, *Tarjeta* o *Nequi / Transferencia*) y generar una factura detallada, impidiendo facturar pedidos vacíos o cancelados. | Alta |
| **RF-12** | Operación en consola e interfaz gráfica | El software debe ofrecer interacción completa tanto por consola como mediante una interfaz gráfica en Swing, operando ambas sobre el mismo núcleo de negocio. | Alta |

<br>
<div align="center">
  <p><b>Integrantes del Equipo</b></p>
  <p>@Ztelech - Jeff Kenneth Maldonado Algarra | jeffk-maldonadoa@unilibre.edu.co</p>
  <p>@danielsebastianlinares87 - Daniel Sebastián Linares Martinez | danielsebastianlinares87@gmail.com</p>
  <p>@Brendam16 - Brenda Madeline Martinez Enriquez | brendam-martineze@unilibre.edu.co</p>
</div>