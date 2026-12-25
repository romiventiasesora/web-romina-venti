# Web Romina Venti

Web de Romina Venti, asesora de imagen, con la app gratuita **Mis Colores**.

- `index.html` y las imágenes de la raíz: la web.
- `app/`: la app Mis Colores, instalable en Android y iPhone desde el navegador
  (manifest, service worker para usarla sin conexión e íconos).

Es un sitio estático: no necesita compilación. Para publicarlo en Netlify,
conectá este repositorio y dejá vacíos el comando de build y el directorio
de publicación (o poné `.`).

Cuando cambies algo de la app, subí el número de `VERSION` en `app/sw.js`
para que los celulares instalados bajen la versión nueva.
