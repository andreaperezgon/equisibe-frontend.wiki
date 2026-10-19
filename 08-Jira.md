# Organización del trabajo en Jira

[Volver al índice](Home)

Jira se utiliza para organizar el trabajo de Equisibé y revisar qué está terminado y qué falta.

[Ver el proyecto EQUISIBÉ](https://andreaperezgon.atlassian.net/jira/software/projects/EQ/boards/103/backlog)

## Cómo se organiza

- **Épica:** agrupa una parte grande, como Administración o Promociones.
- **Historia:** describe algo que necesita hacer el usuario, como consultar sus pedidos.
- **Subtarea:** divide una historia en trabajo más concreto, por ejemplo la pantalla de frontend o la API de backend.
- **Criterios de aceptación:** indican qué debe cumplir una tarea para considerarla terminada.
- **Backlog:** lista del trabajo previsto.
- **Sprint:** grupo de tareas preparado para una etapa de trabajo.

En el proyecto se han organizado tareas en grupos como Sprint 2 — E-commerce y Sprint 3 — Admin y cierre. El nombre de un sprint no significa que esté iniciado; su estado se consulta en Jira.

## Estados

| Estado | Significado |
|---|---|
| Por hacer | Trabajo todavía pendiente |
| En curso | Se ha empezado y falta completar o comprobar |
| Listo | Se ha completado el alcance acordado y su comprobación correspondiente |

No se marca una tarea como lista solo por escribir el código. Hay que revisar sus criterios y comprobar la función.

Algunas funciones de esta entrega se han validado manualmente y otras tienen además pruebas automatizadas. El estado de Jira no sustituye la explicación de esas pruebas.

## Cambios de alcance

Durante el desarrollo se ha ajustado lo que incluye la entrega:

- Se ha quitado el panel para restringir usuarios.
- Los códigos previstos son EQUISIBE10 y EQUISIBE20.
- Crear otros códigos, cambiar porcentajes y configurar vigencia se deja para más adelante.
- Los anuncios normales no tienen imágenes y solo aparecen en Inicio y Tienda.
- El cierre fijo de Tienda tiene cuenta atrás opcional y apertura manual.

Cuando se reduce el alcance, se actualizan la descripción y los criterios. No se presenta la parte pospuesta como si estuviera implementada.

## Relación con GitHub

Jira organiza el trabajo. Git guarda sus versiones y GitHub recibe el código y esta documentación.

El desarrollo se ha realizado en ramas, incluida feature/product-catalog, cuyo trabajo se ha integrado en main.

Un commit no publica por sí solo el código. Push lo envía a GitHub y una fusión incorpora la rama a otra. Ninguno de esos pasos demuestra automáticamente que una tarea está comprobada.

Para facilitar el seguimiento, conviene mencionar la clave de Jira cuando se documente un cambio o una comprobación. No se afirma que exista una sincronización automática entre Jira y GitHub.

## Estado revisado

Consulta del 19 de octubre de 2026:

- Los bloques funcionales de web, cuentas, catálogo, cesta, pedidos, administración y promociones figuran como Listo.
- EQ-35, adaptación a dispositivos, continúa Por hacer.
- EQ-36, calidad y documentación, continúa Por hacer.
- EQ-90, recuperación de contraseña, continúa Por hacer.

Estos estados son una fotografía de esa fecha. La documentación local de esta wiki todavía tiene que publicarse y revisarse; prepararla no cierra automáticamente la tarea de documentación.
## Ejemplos de trabajo relacionado con frontend

| Tarea o grupo | Relación con la interfaz |
|---|---|
| EQ-11, EQ-12 y EQ-13 | Inicio, equipo y A medida |
| EQ-14, EQ-15 y EQ-16 | Contacto, registro e inicio de sesión |
| EQ-18, EQ-19 y EQ-20 | Catálogo, ficha y selector de talla |
| EQ-21 y EQ-22 | Favoritos y cesta |
| EQ-23, EQ-24 y EQ-25 | Direcciones, resumen y acceso al pago |
| EQ-26 y EQ-27 | Historial y Mi cuenta |
| EQ-28, EQ-29 y EQ-30 | Paneles de productos, stock y pedidos |
| EQ-31 y EQ-32 | Precios rebajados y código de descuento |
| EQ-33 y EQ-34 | Anuncios y cuenta atrás |
| EQ-35 | Revisión pendiente de distintos dispositivos |
| EQ-88 | Documentación de funcionamiento y estructura |

El panel, la pantalla de cliente y la API pueden formar parte de una misma historia, pero tienen comprobaciones diferentes.
