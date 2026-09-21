# WebSDK-Liveness-3D&I

Para iniciar un proceso de Liveness-3D&I a través del SDK, invocar el método `startIdentyFace()`.
<a name="modules"></a>
```js
const response = await FAD_SDK.startIdentyFace(credentials, configuration);
```

> :information_source: NOTA:
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada

| Parámetro     | Requerido | Descripción                                                                                                        |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| credentials   | Sí        | Credenciales de la licencia para usar Liveness-3D&I |
| configuration | No        | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo |

## Credenciales 
Solicita al equipo de tecnología de Na-at Technologies una licencia de Liveness-3D&I asociada a tu proyecto.


La estructura de las credenciales proporcionadas al módulo deben tener la siguiente estructura:
```js
{ 
  modelUrl: "XXXXXXXXXXXX"
}
```
Esta licencia es la que se le pasará como entrada al invocar el método [`FAD_SDK.startIdentyFace(....)`](#modules).


## Respuesta

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación.


```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		aligned: string;
                bits_per_pixel: number;
                capture_date: string;
                channels: number;
                height: number;
                width: number;
                quality: IdentyFaceQuality;
                resolution: string;
                templates: IdentyTemplates;
	}
}
```

## Errores

Durante el proceso de Liveness-3D&I, se pueden generar diversos errores. A continuación se muestra la lista:

|Error | Codigo |
|--------------|-------------|
| NO_MODEL_URL | -1 |
| IDENTY_GENERIC | -2 |
| DEVICE_BROWSER_ERROR | 100 |
| ERROR_WEBRTC_NOT_SUPPORTED | 101 |
| ERROR_BROWSER_VERSION_NOT_SUPPORTED | 103 |
| FEEDBACK_CAMERA_ACQUIRING_FAILED | 104 |
| FEEDBACK_DIALOG_CLOSED | 202 |
| FEEDBACK_RETRY| 401 |
| FEEDBACK_RETRY_INSECURE | 408 |
| SERVER_ERROR | 500 |
| TIMEOUT | 501 |
| FEEDBACK_LICENSE_INVALID | 506 |
| ERROR_REQUEST_EXPIRED | 604 |


El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.IdentyFace.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.IdentyFace.NO_MODEL_URL) {
   // do something
   alert('Faltan las credenciales');
  } else if (ex.code === FadSDK.Errors.IdentyFace.TIMEOUT) {
   // restart component
  } else if (ex.code === FadSDK.Errors.IdentyFace.FEEDBACK_RETRY) {
   console.log("Fallo la prueba de vida")
   //restart component
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```
