# Estructura y rutas

[Volver al índice](Home)

## Carpetas

| Carpeta | Responsabilidad |
|---|---|
| views | Pantallas completas |
| components | Piezas reutilizables |
| services | Peticiones con Axios |
| stores | Estado compartido mediante Pinia |
| composables | Lógica reutilizable de Vue |
| router | Rutas y permisos de navegación |
| utils | Funciones de ayuda |

Un componente puede ser un botón, una tarjeta o un formulario. Un composable agrupa lógica que necesita las funciones reactivas de Vue.

useCheckout organiza la selección de dirección, comprobación de compra, código y apertura del pago.

## Rutas públicas

| Ruta | Pantalla |
|---|---|
| / | Inicio |
| /about | Quiénes somos |
| /tailoring | A medida |
| /contact | Contacto |
| /register | Registro |
| /login | Inicio de sesión |
| /shop | Tienda |
| /shop/:id | Ficha de producto |
| /cart | Cesta |

:id representa el identificador de una prenda.

## Rutas con sesión

| Ruta | Pantalla |
|---|---|
| /account | Mi cuenta |
| /account/addresses | Direcciones |
| /checkout | Revisión de compra |
| /orders/:id | Detalle de pedido |

## Rutas de administrador

| Ruta | Pantalla |
|---|---|
| /admin/products | Productos, stock, imágenes y rebajas |
| /admin/orders | Gestión de pedidos |
| /admin/popups | Anuncios y cierre de Tienda |

Vue Router comprueba la sesión y el rol antes de entrar en rutas protegidas. El backend vuelve a comprobar los permisos.

## Datos compartidos

- authStore guarda la cuenta actual y si se ha comprobado la sesión.
- cartStore mantiene las prendas de la cesta.
- favoriteStore gestiona los favoritos de la cuenta.

La cesta se mantiene en memoria con Pinia. sessionStorage conserva una copia temporal por pedido relacionada con el pago; no se presenta como una persistencia completa de toda la cesta entre visitas.

## Elementos compartidos

AppHeader y AppFooter se muestran en la aplicación. ProductCard presenta una prenda. ProductPrice muestra el precio habitual o rebajado.

AdminImagePicker permite seleccionar y subir imágenes. productImageUrl resuelve la dirección de las imágenes subidas al backend.

PromotionalPopup muestra los anuncios únicamente en Inicio y Tienda.

ShopAccessGate consulta si Tienda está abierta antes de mostrar catálogo, fichas o checkout. Si está cerrada sustituye el contenido por el aviso fijo. También evita mostrar productos si no puede comprobar el estado.

## Cuenta atrás y cierre

El estado se consulta al navegar, al recuperar la pestaña y cada 15 segundos. La cuenta se actualiza cada segundo y toma como referencia la hora del servidor.

El tiempo no baja de cero y no abre Tienda automáticamente. Los avisos promocionales normales no se muestran sobre la pantalla de cierre.
