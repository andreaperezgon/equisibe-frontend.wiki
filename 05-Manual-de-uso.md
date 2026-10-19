# Manual de cliente y administrador

[Volver al índice](Home)

## Comprar como cliente

1. Registrarse e iniciar sesión.
2. Abrir Tienda y elegir una prenda.
3. Seleccionar una talla disponible.
4. Añadirla a la cesta.
5. Revisar cantidades y seleccionar una dirección de España.
6. Introducir un código, si se quiere utilizar.
7. Pulsar Comprobar compra y revisar los importes.
8. Pulsar Pagar con Stripe.
9. Consultar el estado desde Mi cuenta.

Mi cuenta reúne perfil, direcciones, cesta, pedidos y favoritos. Los pedidos se muestran en la cuenta que hizo la compra, no en otras cuentas.

## Precios, códigos y envío

- EQUISIBE10 aplica un 10 %.
- EQUISIBE20 aplica un 20 %.
- Se usa un código por pedido.
- El código se aplica al precio efectivo de las prendas, incluso si tienen rebaja.
- El envío no se descuenta.
- El envío cuesta 3,95 € y es gratuito desde 80 € de subtotal tras descuento.
- Los importes se redondean a céntimos por unidad.

Cambiar el código obliga a comprobar la compra de nuevo. Los pedidos ya creados conservan sus importes.

## Productos

En la cuenta administradora, entrar en Administrar productos.

### Crear una prenda

1. Pulsar Nueva prenda.
2. Completar nombre, descripción, precio y categoría.
3. Elegir una imagen JPG o PNG desde los archivos o la galería.
4. Esperar a que se vea la imagen.
5. Guardar el producto.
6. Añadir las unidades disponibles por talla.

La prenda empieza con stock cero. El formulario actual crea las tallas S, M, L y XL. Los productos TU existentes permiten editar su cantidad, pero cambiar el tipo de tallas no está disponible en el formulario.

### Editar, retirar y reactivar

Editar permite cambiar los datos. Retirar oculta el producto de la tienda sin borrarlo. Reactivar lo devuelve al catálogo.

### Stock

Indicar las unidades de cada talla y pulsar Guardar stock. Cero significa agotada. Los valores negativos no se admiten.

### Rebaja

Pulsar Rebaja, introducir un precio inferior al habitual y guardar. En la tienda se muestra el anterior tachado y el nuevo en rojo. Quitar rebaja recupera el precio habitual.

Si se cambia el precio habitual y queda igual o por debajo de la rebaja, esa rebaja se retira.

## Pedidos

El panel separa:

- En proceso: recibidos y en preparación.
- Enviados.
- Entregados.

Los botones permiten avanzar de preparación a enviado y después a entregado. El detalle muestra cliente, prendas y dirección.

Un pedido aparece como recibido cuando su pago ya está confirmado. El administrador no convierte un pago pendiente en pagado desde estos botones.

## Anuncios promocionales

En Popups:

1. Crear un anuncio o pulsar Crear ejemplos 10 % y 20 %.
2. Editar título y texto del motivo.
3. Seleccionar un código o dejarlo vacío.
4. Guardar y activar.

Solo aparecen en Inicio y Tienda. Tienen Copiar código y Cerrar, y vuelven a aparecer al navegar entre esas dos páginas.

Si hay varios activos, se muestra el actualizado más recientemente.

Editar el motivo no cambia el porcentaje. Desactivar un anuncio no desactiva el código en la compra.

## Cerrar Tienda

En Popups → Apertura y cierre de Tienda:

1. Marcar Mantener Tienda cerrada.
2. Escribir título y texto.
3. Activar la cuenta atrás si se necesita e indicar fecha y hora.
4. Guardar.

Sin cuenta atrás se muestra solo el texto. El aviso fijo sustituye al catálogo, las fichas y el checkout. No tiene botón para quitarlo, pero permite volver a Inicio.

El resto de la web y el panel siguen disponibles. También se bloquean las nuevas operaciones de compra en el servidor.

La cuenta atrás se queda en cero. Para reabrir Tienda hay que desmarcar el cierre y guardar.

El cambio se comprueba al navegar, al volver a la pestaña y cada 15 segundos. Recargar comprueba el estado al momento.

Cerrar Tienda no cancela pedidos ni sesiones de Stripe ya abiertas. Un pago que estaba iniciado puede seguir confirmándose.
