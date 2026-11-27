# Modelo de entidades
<img width="2450" height="600" alt="der_modelo_entidades" src="https://github.com/user-attachments/assets/459f44af-aef3-47f0-8bd5-c045bf8276a4" />

**Categorías (`categories`)**: clasifica los productos de la carta (ej. Pizzas, Empanadas, Bebidas) y define a qué sector del local pertenecen para organizar la producción. Cada categoría agrupa muchos productos (relación 1:N).

**Productos (`products`)**: son los platos y artículos que comercializa el restaurante. Guarda nombre, descripción, precio, tiempo de elaboración y estado (activo o archivado). Se vincula a su categoría mediante `category_id`.

**Ingredientes (`ingredients`)**: son los insumos y materias primas del local (muzzarella, jamón, harina). Registra su unidad de medida, costo por unidad y precio de venta como adicional.

**Receta de Productos (`product_ingredients`)**: es la tabla intermedia que resuelve la relación muchos a muchos (N:M) entre productos e ingredientes, respetando la primera forma normal (1FN). Registra qué cantidad exacta de cada insumo consume un producto al elaborarse.

**Promociones (`promotions`)**: son los combos y ofertas comerciales vigentes del local (ej. "Promo 2x1", "Combo Familiar"). Guarda nombre, descripción, precio del combo y si se encuentra activa.

**Productos de la Promoción (`promotion_products`)**: tabla intermedia que resuelve la relación N:M entre promociones y productos en 1FN. Define qué productos componen cada combo y en qué cantidad.

**Cupones (`coupons`)**: administra los códigos de beneficio comercial aplicables en la compra web (ej. "PROMOVERANO"). Guarda el código en mayúsculas, el porcentaje de descuento y su estado (activo o pausado).

**Pedidos (`orders`)**: es el núcleo transaccional del negocio. Registra las compras de todos los canales (tienda web, bot de chat o mostrador presencial). Guarda cliente, dirección de entrega, total a cobrar, costo de envío, medio de pago, estado de preparación, horario programado y canal de origen. Se vincula opcionalmente con el usuario, el repartidor, el turno de caja y el viaje de entrega mediante claves foráneas.

**Ítems del Pedido (`order_items`)**: son las líneas de detalle de cada pedido. Guarda el producto o promoción pedida, el precio unitario cobrado al momento de la compra, la cantidad solicitada y si se trata de una pizza combinada mitad y mitad (mediante `secondary_product_id`).

**Comprobantes de Pago (`payment_proofs`)**: almacena las fotos o archivos de comprobantes de transferencia que el cliente envía para acreditar el pago de su pedido antes del despacho.

**Usuarios (`users`)**: contiene las cuentas del sistema, tanto de clientes registrados (con su nombre, teléfono y dirección habitual) como del personal del restaurante (administradores y operadores), diferenciados por su rol.

**Agenda de Clientes (`clients`)**: directorio que guarda nombre, teléfono y dirección de los clientes que compran por mostrador o chat, permitiendo autocompletar sus datos en próximos pedidos sin obligarlos a crearse una cuenta web.

**Repartidores (`delivery_drivers`)**: representa a los cadetes del local asignados a las entregas a domicilio. Registra nombre, teléfono y si están activos para realizar repartos.

**Viajes de Entrega (`delivery_trips`)**: agrupa varios pedidos a domicilio que salen en un mismo recorrido a cargo de un repartidor, registrando el horario de salida y la duración del viaje.

**Calificaciones del Repartidor (`driver_reviews`)**: guarda el puntaje (de 1 a 5 estrellas) y comentario que el cliente deja sobre la entrega de su pedido. Cada pedido admite como máximo una reseña (relación 1:0..1).

**Turnos de Caja (`cash_shifts`)**: administra la apertura, arqueo y cierre de caja diaria del local. Registra qué empleado abrió y cerró el turno (FK a `users`), los montos iniciales y finales, y si hubo diferencias de plata.

**Movimientos de Caja (`cash_movements`)**: registra cada entrada o salida manual de efectivo durante un turno de caja (ej. pago a proveedores, retiro de recaudación o compra de insumos), con su monto, tipo, categoría y responsable.

# Diagrama de Arquitectura
<img width="1500" height="500" alt="Diagrama-Arquitectura" src="https://github.com/user-attachments/assets/277af3df-bf96-40be-8b0f-a95c99484792" />

**Componentes del diagrama**

**App de Telegram (cliente):** es la interfaz del cliente del restaurante. Ahí pide el menú, elige los productos, da sus datos de entrega y confirma el pedido. También recibe las respuestas del bot y los avisos de estado del pedido. Es de terceros.

**Telegram Bot API:** reenvía cada mensaje del cliente al webhook del backend y entrega en el chat los mensajes del bot. Es de terceros.

**TelegramRouter:** expone POST /api/v1/telegram/webhook, que es por donde llegan los mensajes de Telegram. Verifica el token secreto del webhook (TELEGRAM_WEBHOOK_SECRET) y deja el mensaje procesándose en segundo plano, para responderle enseguida a Telegram.

**TelegramService:** coordina la respuesta a cada mensaje. Muestra "escribiendo…" en el chat mientras espera, le pide la respuesta al ChatService y la envía con sendMessage. Si algo falla, le manda al cliente un mensaje de disculpa.

**ChatService:** es el agente de IA, armado con LangChain. Arma el prompt con las instrucciones del bot, el menú vigente y la memoria de la conversación, y se lo manda a Gemini. Si Gemini pide usar una herramienta, la ejecuta y le devuelve el resultado, hasta tener la respuesta final para el cliente.

**SesionChat:** guarda la memoria de cada conversación, identificada por el chat_id de Telegram. Recuerda los datos del cliente, el pedido en curso, el último pedido registrado y los 12 mensajes más recientes. Después de 2 horas sin actividad olvida la charla y el pedido a medio armar, pero conserva los datos del cliente.

**Herramientas (tools del agente):** son las funciones que Gemini puede pedir que se ejecuten:

* calcular_y_preparar_pedido: calcula los precios y el total con los valores de la base y valida el horario programado. Con eso arma el resumen que se le muestra al cliente.
* confirmar_y_guardar_pedido: cuando el cliente confirma el resumen, registra el pedido en la base con estado "Pendiente".
obtener_menu_actual: lee los productos activos con su precio y categoría.

**OrderNotificationService:** avisa al cliente por Telegram cuando el local cambia el estado de su pedido: aceptado (con la demora estimada o el horario programado), rechazado, en camino o listo para retirar.

**Panel de Comandas (empleado del local):** es el tablero web donde el empleado ve los pedidos pendientes y los acepta o rechaza con PATCH /orders/{id}/status. Ese cambio de estado dispara la notificación al cliente.

**Google Gemini API:** interpreta los mensajes del cliente y decide qué responder o qué herramienta usar (gemini-3.5-flash-lite). Es de terceros.

**PostgreSQL:** es la base de datos del sistema. Guarda el menú (products, categories), los pedidos (orders) y los productos de cada pedido (order_items).