# WebSDK-Fingerprints&I

Para iniciar un proceso de Fingerprints&I a través del SDK, invocar el método `startIdentyFingerprints()`.
<a name="modules"></a>
```js
const response = await FAD_SDK.startIdentyFingerprints(detectionModes, credentials, configuration);
```

> :information_source: NOTA:
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada

| Parámetro     | Requerido | Descripción                                                                                                        |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| detectionModes | Si       | Arreglo de strings de huellas a capturar |
| credentials   | Sí        | Credenciales de la licencia para usar Fignerprints |
| configuration | No        | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo |

Valores para detectionModes
|Tipo de huella|
|--------|
|L4F |
|LEFT_INDEX |
|LEFT_MIDDLE |
|LEFT_RING |
|LEFT_LITTLE |
|LEFT_THUMB |
|R4F |
|RIGHT_INDEX |
|RIGHT_MIDDLE |
|RIGHT_RING |
|RIGHT_LITTLE |
|RIGHT_THUMB |

## Credenciales 
Solicita al equipo de tecnología de Na-at Technologies una licencia de Fingerprints&I asociada a tu proyecto.


La estructura de las credenciales proporcionadas al módulo deben tener la siguiente estructura:
```js
{ 
  modelUrl: "XXXXXXXXXXXX"
}
```
Esta licencia es la que se le pasará como entrada al invocar el método [`FAD_SDK.startIdentyFingerprints(....)`](#modules).


## Respuesta

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación.


```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		left: FingersData,
                right: FIgnersData
	}
}
```

## Errores

Durante el proceso de Fingerprints&I, se pueden generar diversos errores. A continuación se muestra la lista:

|Error | Codigo |
|--------------|-------------|
|NO_CREDENTIALS | -1|
|NO_BASE_URL | -2|
|NO_FINGERS | -3|
|PREINITIALIZE | -4|
|FLASH | -5|
|IDENTY_GENERIC | -6|
|DEVICE_BROWSER_ERROR | -7|
|ERROR_WEBRTC_NOT_SUPPORTED | -8|
|FEEDBACK_CAMERA_ACQUIRING_FAILED | -9|
|ERROR_BROWSER_VERSION_NOT_SUPPORTED | -10|
|ERROR_SERVER_CONNECTION_FAILURE | -11|
|FEEDBACK_LICENSE_INVALID | -12|
|ERROR_REQUEST_EXPIRED | -13|
|ERROR_SERVER_INTERNAL | -14|
|ERROR_INVALID_JSON | -15|
|FEEDBACK_RETRY | -16|
|ERROR_CLIENT_NOT_EXISTS | -17|
|FEEDBACK_MATCHING_ERROR | -18|
|ERROR_INVALID_IMAGE | -19|
|ERROR_INVALID_FORMAT | -20|
|ERROR_INVALID_MATCH_LEVEL | -21|
|ERROR_INVALID_AS_LEVEL | -22|
|NO_TEMPLATES_SPECIFIED | -23|
|ERROR_WRONG_RESOLUTION | -24|
|TIME_OUT | -25|


El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.Identy.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.Identy.NO_MODEL_URL) {
   // do something
   alert('Faltan las credenciales');
  } else if (ex.code === FadSDK.Errors.Identy.TIME_OUT) {
   // restart component
  } else if (ex.code === FadSDK.Errors.Identy.FEEDBACK_RETRY) {
   console.log("Fallo la captura de huellas")
   //restart component
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```
