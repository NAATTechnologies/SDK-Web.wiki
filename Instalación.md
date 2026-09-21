# Módulos ESM

### Para npm instale la librería con el comando:
```bash
npm install @fad-producto/fad-sdk 
```
### Para el archivo JS
Descarga el archivo `fad-sdk.min.js` que se encuentra en la carpeta web-sdk del repositorio.

Dentro del archivo JS donde se quiere utilizar el SDK debes importar el objeto `FadSDK`.

Importar el objeto `FadSDK` desde la libreria npm
 
```js
import FadSDK from '@fad-producto/fad-sdk';
```
Importar el objeto `FadSDK` desde el archivo JS

```js
import FadSDK from 'fad-sdk.min.js';
```

> :warning: Nota importante para **Vanila JS**
>
> Para esta forma de implementación recuerda que al importar tu script desde el HTML, debe especificarse que es de tipo módulo
> ```html
> <!DOCTYPE html>
> <html lang="es">
>  <head> </head>
>  <body>
>   ...
>   <script src="index.js" type="module"></script>
>  </body>
> </html>
> ```