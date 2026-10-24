# 🚀 Funcionalidades
* Configuración de horarios de atención y validación para pedidos inmediatos y programados
* Gestión de ingredientes, recetas y reportes de consumo proyectado de stock
* Administración integral del catálogo de productos, precios y categorías desde una sección
* Personalización de identidad visual con logo, paleta de colores y datos de contacto
* Directorio de repartidores y asignación directa en comandas de delivery
* Checkout web integrado con cobro y acreditación automática mediante MercadoPago
* Generación de links de pago de MercadoPago y confirmación automática en el chatbot
* Protocolo de derivación a atención humana ante consultas complejas en el chat
* Segmentación y filtrado de comandas por sector de preparación (Cocina, Pizzería y Barra)
* Blindaje de seguridad en prompts, sanitización de datos y validación de órdenes en el bot

# ✨ Historias de Usuario
26 UH - Relacionado a "Restricción por horario laboral" El cliente intenta realizar un pedido inmediato o programado. El sistema valida las franjas horarias configuradas por el dueño y bloquea la orden si el local se encuentra cerrado.

27 UH - Relacionado a "Gestión de recetas e ingredientes" El dueño carga la receta de cada plato y consulta el reporte de ventas. El sistema calcula con exactitud el consumo total de insumos para facilitar la reposición y compra de stock.

28 UH - Relacionado a "Gestión integral de catálogo" El administrador organiza su oferta gastronómica desde un único panel. El sistema permite crear, editar y categorizar productos manteniendo el menú actualizado en tiempo real.

29 UH - Relacionado a "Identidad visual y configuración web" El dueño sube el logo del negocio, define los colores y carga la información de contacto. El sistema adapta la interfaz pública y el panel administrativo reflejando la identidad de la marca.

30 UH - Relacionado a "Registro y asignación de repartidores" El encargado despacha los pedidos listos para entrega a domicilio. El sistema permite seleccionar y asociar un repartidor a la comanda para llevar un control estricto de los envíos.

31 UH - Relacionado a "Pagos con MercadoPago en la Web" El cliente elige pagar con medios digitales desde la tienda web. El sistema procesa el cobro a través de Checkout Pro y acredita automáticamente el pedido en el tablero al confirmarse el pago.

32 UH - Relacionado a "Pagos con MercadoPago en el Chatbot" El cliente confirma su pedido mediante la conversación con el bot. El sistema genera un link de pago directo de MercadoPago y notifica la acreditación del pago sin salir del chat.

33 UH - Relacionado a "Derivación a atención humana" El cliente solicita interactuar con una persona mientras chatea con el bot. El sistema pausa las respuestas automatizadas y deriva la conversación a un operador para resolver dudas específicas.

34 UH - Relacionado a "Comandas por sector de preparación" El personal de cocina, pizzería o barra accede al tablero de pedidos. El sistema divide y segmenta las comandas entrantes según su área de trabajo para que cada sector vea únicamente lo que debe elaborar.

35 UH - Relacionado a "Seguridad de respuestas del bot" Un usuario interactúa con el chatbot enviando peticiones maliciosas o datos anómalos. El sistema bloquea prompt injections, valida cantidades y sostiene los precios oficiales de la base de datos sin desvíos.