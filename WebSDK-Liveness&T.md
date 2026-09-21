# WebSDK-Liveness&T

Para iniciar un proceso de Liveness&T a través del SDK, invocar el método `startLivenessToc()`.
<a name="modules"></a>
```js
const response = await FAD_SDK.startLivenessToc(credentials, configuration);
```

> :information_source: NOTA:
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada

| Parámetro     | Requerido | Descripción                                                                                                        |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| credentials   | Sí        | Credenciales para usar TOC Liveness |
| configuration | No        | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo |

## Credenciales 
Solicita al equipo de tecnología de Na-at Technologies una licencia de Liveness&T asociada a tu proyecto.


La estructura de las credenciales proporcionadas al módulo deben tener la siguiente estructura:
```js
{ 
  app: "XXXXXXXXXXXX"
}
```
Esta licencia es la que se le pasará como entrada al invocar el método [`FAD_SDK.startLivenessToc(....)`](#modules).


## Respuesta

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación.


```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		faceScan: string,
        tocToken: string
	}
}
```

## Errores

Durante el proceso de Liveness&T, se pueden generar diversos errores. A continuación se muestra la lista:

|Error | Codigo |
|--------------|-------------|
| INVALID_USER | 0 |
| SERVICE_ERROR | 1 |
| USER_DATA_REQUIRED | 2 |
| UNKNOWN_ERROR | 3 |
| HTTPS_REQUIRED | 4 |
| TIMEOUT_EXCEEDED | 402 |
| USER_CANCELLED | 403 |
| INTERNET_CONNECTION_PROBLEMS | 404 |
| INVALID_SESSION_ID | 405 |
| ENDPOINT_RESOLUTION_ERROR | 406 |
| CAMERA_NOT_AVAILABLE | 407 |
| BROWSER_NOT_SUPPORTED | 408 |
| CAMERA_PERMISSION_DENIED | 409 |
| MISSING_SESSION_ID | 411 |
| FACE_VALIDATION_FAILED | 430 |
| UNCONTROLLED_ERROR | 450 |
| SYSTEM_INTERNAL_ERROR | 701 |
| FACE_BLURRY | 703 |
| FACE_NOT_CENTERED | 704 |
| FACE_NOT_FOUND | 705 |
| FACE_TOO_FAR | 706 |


El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.LivenessToc.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.LivenessToc.SERVICE_ERROR) {
   // do something
   alert('Ocurrió un error en el servicio');
  } else if (ex.code === FadSDK.Errors.LivenessToc.TIMEOUT_EXCEEDED) {
   // restart component
  } else if (ex.code === FadSDK.Errors.LivenessToc.FACE_BLURRY) {
    //restart component
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```
