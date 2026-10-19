# Instalación y arranque

[Volver al índice](Home)

## Requisitos

Git, Node.js y npm. Para utilizar los datos y las cuentas también debe estar arrancado el backend según su wiki.

El archivo package-lock.json actual contiene dependencias que piden Node 22.22.2 o posterior de la rama 22, 24.15.0 o posterior de la rama 24, o versiones 26 en adelante.

Comprobar versiones:

~~~bash
node --version
npm --version
~~~

## Descargar y arrancar

~~~bash
git clone https://github.com/andreaperezgon/equisibe-frontend.git
cd equisibe-frontend
npm ci
npm run dev
~~~

El trabajo documentado está integrado en main. En una instalación existente, entra en la carpeta que contiene package.json; puede haber otra carpeta interior con el mismo nombre.

npm ci instala lo fijado en package-lock.json. npm run dev inicia Vite.

Abre la URL Local de la terminal. La dirección prevista es http://localhost:5173.

## Conexión con el servidor

La API está referenciada como http://localhost:8080/api. El backend permite el origen http://localhost:5173.

Si Vite cambia de puerto porque 5173 está ocupado, hay que revisar o liberar el puerto. Otro puerto no funciona automáticamente con la configuración actual.

Para pagos deben estar abiertos el backend y el listener de Stripe. Las claves de Stripe se configuran en el backend, nunca en el frontend.

## Preparar la versión compilada

~~~bash
npm run build
npm run preview
~~~

build genera la carpeta dist. preview sirve para revisar esa compilación localmente y puede usar otro puerto. Para probar operaciones con sesión desde ese origen hay que revisar CORS; no se da por hecho que funcione igual que 5173.

## Móvil e iPad

localhost apunta al dispositivo que lo abre. Para utilizar la web desde otro dispositivo hay que configurar la dirección del ordenador o un dominio y revisar Vite, CORS y las direcciones de la API, imágenes y retorno de Stripe.

El selector de imágenes puede abrir archivos o galería, pero HEIC no está admitido. Se utilizan JPG y PNG.
