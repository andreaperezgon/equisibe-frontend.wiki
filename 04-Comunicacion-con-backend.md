# Comunicación con el backend

[Volver al índice](Home)

Axios envía peticiones a http://localhost:8080/api. Las rutas completas y sus datos están en la [API del backend](https://github.com/andreaperezgon/equisibe-backend/wiki/04-API).

## Sesión

La sesión se reconoce con una cookie llamada JSESSIONID. Las llamadas que la necesitan utilizan withCredentials: true.

No se utiliza JWT en esta implementación.

## CSRF

Antes de modificar datos se consulta /auth/csrf. La respuesta incluye el nombre de la cabecera y el token que hay que enviar.

El token CSRF ayuda a impedir que otra web envíe acciones no deseadas usando nuestra sesión.

El frontend obtiene un token actualizado al realizar las operaciones correspondientes. Después de login no debe reutilizarse el token anterior.

## Servicios principales

| Servicio | Uso |
|---|---|
| authService | Registro, sesión y cuenta actual |
| productService | Catálogo y ficha |
| favoriteService | Favoritos |
| shippingAddressService | Direcciones |
| checkoutService | Comprobar la compra |
| orderService | Crear y consultar pedidos, abrir Stripe |
| adminProductService | Administrar productos e imágenes |
| adminOrderService | Administrar pedidos |
| popupService | Anuncios activos y administración |
| shopSettingsService | Apertura/cierre y cuenta atrás |

## Ejemplo de compra

~~~json
{
  "shippingAddressId": 1,
  "items": [
    { "productId": 1, "size": "S", "quantity": 1 }
  ],
  "promoCode": "EQUISIBE10"
}
~~~

El código es opcional. Los identificadores deben existir y corresponder al usuario cuando sea necesario.

El servidor devuelve los importes comprobados. El frontend muestra el código, el ahorro y el total.

Cambiar dirección, prendas o código invalida la comprobación previa. Una vez creado el pedido, no se cambia su importe modificando el campo del código.

## Pago

1. Crear el pedido con las líneas y el código.
2. Pedir su sesión de pago.
3. Redirigir a la URL HTTPS de checkout.stripe.com.
4. Mostrar el pedido al volver.

La vuelta desde Stripe no confirma el pago. El servidor recibe un aviso de Stripe y actualiza el pedido después de verificarlo.

## Imágenes

Se utiliza FormData con el campo file. El navegador completa Content-Type para la subida.

Se aceptan JPG/PNG, hasta 10 MB y 16 megapíxeles. La dirección recibida se guarda en el producto y se usa para mostrarlo.

Las imágenes del directorio público y las subidas al backend tienen orígenes distintos. productImageUrl conserva las primeras y añade el origen del backend a /api/product-images/.

## Errores

La web muestra mensajes para sesión caducada, datos incorrectos, falta de stock o fallos de conexión.

Cuando el backend devuelve 503 por cierre, Tienda y checkout deben permanecer bloqueados. El servidor también impide las operaciones nuevas: la protección no depende solo de ocultar los botones.

Si se cambia de dominio o puerto hay que revisar los servicios, la utilidad de imágenes, CORS y las URL de retorno. Actualmente estas direcciones no están reunidas en una única configuración.
