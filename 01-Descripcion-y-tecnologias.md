# Descripción y tecnologías

[Volver al índice](Home)

El frontend es la parte visible de Equisibé. Muestra la información del taller, permite comprar y ofrece las pantallas de cliente y administrador.

El navegador se comunica con el backend para obtener datos y guardar cambios. No se conecta directamente a MySQL.

## Tecnologías

| Tecnología | Para qué se usa |
|---|---|
| Vue 3 | Crear las pantallas y componentes |
| Vue Router | Navegar entre páginas |
| Pinia | Compartir datos de cuenta, cesta y favoritos |
| Axios | Enviar peticiones al servidor |
| Tailwind CSS 4 | Aplicar estilos y adaptar tamaños |
| Vite 8 | Arrancar la web y preparar su versión compilada |
| Vitest | Ejecutar pruebas |
| Vue Test Utils | Montar componentes en pruebas |
| jsdom | Simular funciones del navegador durante las pruebas |

Las versiones se declaran en package.json. package-lock.json fija las versiones concretas instaladas.

## Funciones

Inicio, información del equipo, A medida, contacto, registro, login, catálogo, ficha, cesta, direcciones, favoritos, historial de pedidos y paneles administrativos.

También incluye precios rebajados, campo de código promocional, anuncios de texto con código copiable y aviso fijo cuando Tienda está cerrada.

## Tipos de cuenta

CUSTOMER utiliza su área privada. ADMIN gestiona productos, pedidos, anuncios y apertura/cierre de Tienda.

La web adapta la navegación al rol, pero el servidor también comprueba los permisos. Ocultar un botón no es suficiente para proteger una operación.

## Alcance

Los pagos están en pruebas. Los únicos códigos de esta entrega son EQUISIBE10 y EQUISIBE20.

Hay estilos responsive, pero la revisión completa de móvil, tablet y accesibilidad sigue pendiente. Responsive significa que el diseño se adapta a distintos tamaños de pantalla.
