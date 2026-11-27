<img width="2450" height="700" alt="der_modelo_entidades" src="https://github.com/user-attachments/assets/459f44af-aef3-47f0-8bd5-c045bf8276a4" />

### Componentes del modelo de entidades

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