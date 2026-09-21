# WebSDK-Liveness-3D

Para iniciar un proceso de Liveness-3D a través del SDK, invocar el método `startFacetec()`.
<a name="modules"></a>
```js
const response = await FAD_SDK.startFacetec(credentials, configuration);
```

> :information_source: NOTA:
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada

| Parámetro     | Requerido | Descripción                                                                                                        |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| credentials   | Sí        | Credenciales de la licencia para usar Liveness-3D |
| configuration | No        | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo |
| middleware    | No        | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo |

## Credenciales 
Solicita al equipo de tecnología de Na-at Technologies una licencia de Liveness-3D asociada a tu proyecto.


La estructura de las credenciales proporcionadas al módulo deben tener la siguiente estructura:
```js
{ 
  deviceKeyIdentifier: 'XXXXXXXXXXXXXXXXXX',
  baseURL: '',
  publicFaceScanEncryptionKey: '-----BEGIN PUBLIC KEY-----\n' +
    'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' +
    'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' +
    'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' +
    'XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' +
    '-----END PUBLIC KEY-----',
  productionKeyText: {
    domains: 'XXXXXXXXXXXXXXXXXX',
    expiryDate: 'XXXX-XX-XX',
    key: 'XXXXXXXXXXXXXXXXXX'
  }
}
```
Esta licencia es la que se le pasará como entrada al invocar el método [`FAD_SDK.startFacetec(....)`](#modules).


## Middleware

Liveness-3D también puede ser utilizado con el middleware de FAD. Para este escenario en el campo de credenciales se debe pasar un `null` y en el parámetro de `middleware` los valores con los que se registraron las credenciales. La estructura del objeto es la siguiente:

```ts
{
	useMiddleware: boolean;
	app: string;
	additionalInfo: {
		processTypeId: ProcessTypeId;
	}
}
```

### ProcessTypeId

El parámetro `processTypeId` puede tener los siguientes valores:

```js
// Para procesos de validación
FadSDK.Constants.Facetec.ProcessType.VALIDATION;
//o para procesos de enrolamiento
FadSDK.Constants.Facetec.ProcessType.ENROLLMENT;
// o para procesos de firma
FadSDK.Constants.Facetec.ProcessType.SIGNATURE;
// o para procesos de videoconferencia
FadSDK.Constants.Facetec.ProcessType.VIDEOCONFERENCE;
// o para otro tipo de procesos
FadSDK.Constants.Facetec.ProcessType.OTHER;
```

> Ejemplo:
>
> ```js
> const response = await FAD_SDK.startFacetec(null, configuration, 
> {
> 	useMiddleware: true,
> 	app: "My App",
> 	additionalInfo: {
> 		processTypeId: FadSDK.Constants.Facetec.ProcessType.SIGNATURE
> 	}
> });
> ```

## Respuesta

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación.


```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		faceScan: string | null;
		auditTrail: string[];
		lowQualityAuditTrail: string[];
		sessionId: string | null;
		status: number;
	}
}
```

## Errores

Durante el proceso se pueden generar diferentes tipos de error agrupados en función de la parte del proceso en la que se generó el error.
Por el motivo anterior, la respuesta de error de Liveness-3D contiene (además del código y una descripción) el tipo.

```js
ResponseError <T> {
	code: T
	error: string;
	type: string;
}
```

Los tipos de error pueden ser:
|Tipo de error | Descripción |
|--------------|-------------|
|FaceTecSDKStatus | Error generado durante la inicialización del SDK |
| FaceTecSessionStatus | Error generado durante el proceso |
|FacetecMiddlewareError| Error generado durante la solicitud de las credenciales al middleware|

### FaceTecSDKStatus

| Error                                      | Código |
| ------------------------------------------ | ------ |
| NEVERIN_ITIALIZED                          | 0      |
| NETWORK_ISSUES                             | 2      |
| INVALID_DEVICE_KEY_IDENTIFIER              | 3      |
| VERSION_DEPRECATED                         | 4      |
| DEVICE_NOT_SUPPORTED                       | 5      |
| DEVICE_IN_LANDSCAPE_MODE                   | 6      |
| DEVICE_LOCKED_OUT                          | 7      |
| KEY_EXPIRED_OR_INVALID                     | 8      |
| IFRAME_NOT_ALLOWED_WITHOUT_PERMISSION      | 9      |
| STILL_LOADING_RESOURCES                    | 10     |
| RESOURCES_COULD_NOT_BE_LOADED_ON_LAST_INIT | 11     |

### FaceTecSessionStatus

| Error                                                    | Código |
| -------------------------------------------------------- | ------ |
| NEVER_INITIALIZED                                        | 0      |
| MISSING_GUIDANCE_IMAGES                                  | 1      |
| TIMEOUT                                                  | 2      |
| CONTEXT_SWITCH                                           | 3      |
| PROGRAMMATICALLY_CANCELLED                               | 4      |
| ORIENTATION_CHANGE_DURING_SESSION                        | 5      |
| LANDSCAPE_MODE_NOT_ALLOWED                               | 6      |
| USER_CANCELLED                                           | 7      |
| USER_CANCELLED_FROM_NEW_USER_GUIDANCE                    | 8      |
| USER_CANCELLED_FROM_RETRY_GUIDANCE                       | 9      |
| USER_CANCELLED_WHEN_ATTEMPTING_TO_GET_CAMERA_PERMISSIONS | 10     |
| LOCKED_OUT                                               | 11     |
| CAMERA_NOT_ENABLED                                       | 12     |
| NON_PRODUCTION_MODE_DEVICE_KEY_IDENTIFIER_INVALID        | 13     |
| DOCUMENT_NOT_READY                                       | 14     |
| SESSION_IN_PROGRESS                                      | 15     |
| CAMERA_NOT_RUNNING                                       | 16     |
| INITIALIZATION_NOT_COMPLETED                             | 17     |
| UNKNOWN_INTERNAL_ERROR                                   | 18     |
| USER_CANCELLED_VIA_CLICKABLE_READY_SCREEN_SUBTEXT        | 19     |
| NOT_ALLOWED_USE_IFRAME_CONSTRUCTOR                       | 20     |
| NOT_ALLOWED_USE_NON_IFRAME_CONSTRUCTOR                   | 21     |
| I_FRAME_NOT_ALLOWED_WITHOUT_PERMISSION                   | 22     |
| STILL_LOADING_RESOURCES                                  | 23     |
| RESOURCES_COULD_NOT_BE_LOADED_ON_LAST_INIT               | 24     |
| RESOURCES_COULD_NOT_BE_LOADED                            | 25     |
| REQUIRED_CREDENTIALS                                     | 26     |
| REQUIRED_MIDDLEWARE_INFO                                 | 27     |
| MAX_ATTEMPTS                                             | -1     |

### FacetecMiddlewareError

|Error                             | Código |
| --------------------------------- | ------ |
| FACETEC_MIDDLEWARE_CREDENTIALS    | -1     |
| FACETEC_MIDDLEWARE_REQUEST_FAILED | -2     |

El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.Facetec.Session.*`, `FadSDK.Errors.Facetec.Status.*` y/o `FadSDK.Errors.Facetec.Middleware.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.Facetec.Session.CAMERA_NOT_RUNNING) {
   // do something
   alert('Cámara no soportada, intenta en otro dispositivo');
  } else if (ex.code === FadSDK.Errors.Facetec.Session.INITIALIZATION_NOT_COMPLETED) {
   // restart component
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```
