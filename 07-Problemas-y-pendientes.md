# Problemas habituales y pendientes

[Volver al índice](Home)

| Problema | Qué revisar |
|---|---|
| npm no encuentra package.json | Carpeta correcta del frontend |
| No abre la web | Terminal de Vite y dirección Local |
| Vite usa otro puerto | Disponibilidad de 5173 y configuración CORS |
| No carga datos | Backend, puerto 8080 y peticiones de la pestaña Red |
| No autoriza una operación | Sesión, rol y token CSRF |
| No se ve una imagen subida | Servidor, ruta y archivo guardado |
| No admite la foto | JPG/PNG; HEIC no está soportado |
| No aparecen pedidos | Cuenta con la que se realizó la compra |
| Tienda bloqueada | Configuración de cierre en el panel |
| Cuenta atrás en cero y sigue cerrada | Comportamiento previsto; abrir manualmente |
| No abre desde el móvil | localhost no apunta al ordenador desde otro dispositivo |

## Trabajo pendiente

- Revisión completa de responsive y accesibilidad.
- Interfaz de acceso con Google y recuperación de contraseña.
- Más pruebas de paneles, imágenes, anuncios y cierre.
- Configuración del frontend para un dominio real.
- Política de cambios/devoluciones y textos legales definitivos.
- Cambiar el tipo de tallas de una prenda desde el formulario.

La creación de otros códigos y sus fechas se deja para más adelante. El panel de restricciones de usuarios se ha quitado del alcance.

La política comercial todavía no se considera aprobada ni publicada.

## Git y publicación

Un commit guarda una versión local; push la envía a GitHub. Fusionar incorpora el trabajo de una rama en otra. Desplegar publica la aplicación para su uso: no ocurre automáticamente por hacer push.

Las ramas anteriores de esta entrega están incluidas en main. Antes de nuevos cambios hay que revisar el estado del repositorio, preparar una rama de trabajo cuando corresponda y repetir las pruebas afectadas.

La wiki utiliza un repositorio separado .wiki.git. Los cambios del README pertenecen al repositorio del frontend y necesitan su propio commit.
