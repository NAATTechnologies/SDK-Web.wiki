# WebSDK-CaptureId

Para iniciar un proceso de captura de id a través del SDK, invocar el método `startCaptureId()`.

```js
const response = await FAD_SDK.startCaptureId( configuration );
```
> :information_source: NOTA: 
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada
| Parámetro        | Requerido    | Descripción |
| -----------      |  ----------  | -------   |
| configuration    | No           | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo  | 

## Respuesta 

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación:

```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		ocr: ServerOcr,
                image: GenericFrontBackData<IdImageResponse>,
                classification: GlobalCaptureIdClassification,
                qualityAssessment: QualityAssessment,
                traceability: ServerTraceability
	}
}
```
## Errores

Durante el proceso de captura de id, se pueden generar diversos errores. A continuación se muestra la lista:

| Error | Código|
|---| ----|
|  BROWSER_NOT_SUPPORTED |  -1 |
|  NOT_ACCEPT_CAMERA_PERMISSION |  -2 |
|  NOT_READABLE_CAMERA|  -3 |
|  SERVICE_ERROR|  -4 |
|  USER_REQUIRED |  -5 |
|  INVALID_USER |  -6 |
|  VIDEO_PLAYING_ERROR|  -7 |
|  MODEL_FAILED|  -8 |
|  TF_LITE_ERROR|  -9 |
|  WORKER_ERROR|  -10 |

El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.CaptureId.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.CaptureId.NOT_ACCEPT_CAMERA_PERMISSION) {
   // do something
   alert('La cámara web o el micrófono están siendo usadas por otra aplicación');
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```