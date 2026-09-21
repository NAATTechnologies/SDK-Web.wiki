# WebSDK-Videoagreement

Para iniciar un proceso de videoacuedo a través del SDK, invocar el método `startVideoagreement()`.

```js
const response = await FAD_SDK
.startVideoagreement( legend, configuration );
```
> :information_source: NOTA: 
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada
| Parámetro        | Requerido    | Descripción |
| -----------      |  ----------  | -------   |
| legend        | Sí  | Leyenda de aceptación que deberá ser leída por el usuario  | 
| configuration        | No  | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo  | 

## Respuesta 

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación:

```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		video: Blob;
  		selfie?: string;
	}
}
```
## Errores

Durante el proceso de Videoacuerdo, se pueden generar diversos errores. A continuación se muestra la lista:

| Error | Código|
|---| ----|
|  BROWSER_NOT_SUPPORTED |  -1 |
|  NOT_ACCEPT_CAMERA_PERMISSION |  -2 |
|  VIDEO_CREATION_FAIL |  -3 |
|  MEDIA_RECORDER_ERROR |  -4 |
|  FACE_UNDETECTED |  -5 |
|  REQUIRED_LEGEND |  -6 |
|  VIDEO_EMPTY |  -7 |
|  NOT_READABLE_CAMERA |  -8 |
|  MEDIA_RECORDER_NOT_SUPPORTED |  -9 |
|  NO_AUDIO |  -10 |
|  CONTEXT_SWITCH |  -11 |
|  VIDEO_PLAYING_ERROR |  -12 |

El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.Videoagreement.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.Videoagreement.NOT_ACCEPT_CAMERA_PERMISSION) {
   // do something
   alert('Cámara no soportada, intenta en otro dispositivo');
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```