# Pruebas del frontend

[Volver al índice](Home)

## Ejecutar

Desde la carpeta con package.json:

~~~bash
npm test -- --maxWorkers=1
npm run build
~~~

El primer comando ejecuta las pruebas con Vitest. El segundo comprueba la compilación de Vite.

maxWorkers=1 permite ejecutar con menos consumo de memoria.

## Herramientas

- Vitest: ejecuta las pruebas.
- Vue Test Utils: permite montar y comprobar componentes.
- jsdom: simula funciones del navegador.
- Mocks: sustituyen servicios por respuestas controladas durante una prueba.

## Qué hay probado

Existen pruebas de vistas, componentes, servicios y estado, incluidas cuenta, favoritos, cesta y checkout.

Los paneles recientes, imágenes, anuncios y cierre necesitan más pruebas automatizadas específicas.

Durante la integración en main, la usuaria confirmó las pruebas y la compilación del frontend en verde. Es un resultado de esa versión: los cambios futuros necesitan su propia comprobación.

No se fija un número permanente de pruebas porque cambia con el código.

## Comprobaciones manuales comunicadas

- Favoritos e historial de la cuenta.
- Creación, edición, retirada y reactivación de productos.
- Subida de imágenes y persistencia del stock.
- Avance y separación de estados de pedidos.
- Aplicación de EQUISIBE10 y EQUISIBE20 en el resumen.
- Anuncios solo en Inicio y Tienda.
- Cierre fijo con y sin cuenta atrás.
- Pago correcto de prueba y tarjeta rechazada.

## Repaso visual pendiente

Probar móvil, tablet y ordenador para detectar textos cortados, desbordamientos, botones difíciles de usar y formularios incómodos.

También revisar teclado, foco visible, etiquetas, mensajes de error y lectura de ventanas.

Compilar sin errores no sustituye esta revisión. Tener estilos responsive tampoco garantiza que todas las pantallas hayan sido comprobadas.

Al registrar un resultado, incluir fecha, commit, pasos y error. No adjuntar datos personales ni claves.

No se ha ejecutado una nueva batería durante la redacción de esta wiki.
