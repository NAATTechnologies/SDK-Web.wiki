# WebSDK-Capture-id&R

Para iniciar un proceso de Capture-id&R a través del SDK, invocar el método `startRegula()`.

```js
const response = await FAD_SDK.startRegula(
	credentials, 
	captureType,
        idData, 
	idPhoto,  
	configuration
);
```
> :information_source: NOTA: 
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada
| Parámetro        | Requerido    | Descripción |
| -----------      |  ----------  | -------   |
| credentials        | Sí  | Credenciales de la licencia para usar Capture-id&R | 
| idData        | Sí  | Indica si se requiere agregar el OCR a la respuesta final|
| idPhoto        | Sí  | Indica si se requiere agregar la imagen del recorte de la cara, sólo funciona si idData es true|
| captureType        | Sí  | Indica el tipo de captura. Puede ser _maunal_ o _automático_ | 
| configuration        | No  | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo  | 

### Credentials
Objeto que contiene la licencia en base64 para Capture-id&R y el apiBasePath.

```js
const credentials = {
    license: 'base_64_string',
    apiBasePath: 'https://exammple.com/' //Optional param
}
```

### CaptureType
El parámetro captureType solo puede tener dos valores constantes. Para acceder a estos valores por medio del SDK usa:
```js
// automaatic
FadSDK.Constants.Regula.CaptureType.DOCUMENT_READER
// or manual
FadSDK.Constants.Regula.CaptureType.CAMERA_SNAPSHOT
```
> Ejemplo:
> ```js
> const response = await FAD_SDK.startRegula(
>	credentials, 
>	FadSDK.Constants.Regula.CaptureType.DOCUMENT_READER,
>   true, 
>   true
> );
> ```

## Respuesta 

La promesa puede resolverse en dos escenarios: el proceso concluyó satisfactoriamente o el proceso fue cerrado por el usuario.

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación. 

>Toma en cuenta que puede que alguna de las propiedades mostradas a continuación no se haya podido extraer debido a la la calidad de la imágen, brillo, sombra o porque el dato no se encuentre al procesar las imágenes, .

```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		id: {
			front: string;
			back: string;
		}
		idData: {
			ocr: {
				address?: string;
				addressCity?: string;
				addressLine1?: string;
				addressLine2?: string;
				addressPostalCode?: string;
				backNumber?: string;
				backSeccion?: string;
				birthDate?: string;
				curp?: string;
				documentClassName?: string;
				documentNumber?: string;
				expirationDate?: string;
				extractedBirthDate?: string;
				fathersSurname?: string;
				fingerprint?: string;
				firstName?: string;
				frontSeccion?: string;
				fullName?: string;
				givenName?: string;
				issueDate?: string;
				issuingStateCode?: string;
				issuingStateName?: string;
				middleName?: string;
				mothersSurname?: string;
				personalNumber?: string;
				photo?: string;
				registrationDate?: string;
				registrationYear?: string;
				registrationYearAndVerificationNumber?: string;
				sex?: string;
				signature?: string;
				surname?: string;
				verificationNumber?: string;
				voterKey?: string;
				ocrNumber?: string;
			}
		},
		idPhoto: 'data:image/png;base64,iVBORw0KG...',
		regulaData: [{...}, {...}, {...}, {...}, {...}, {...}],
		regulaResponse: {...}
	}
}
```


## Errores

Durante el proceso de Capture-id&R, se pueden generar diversos errores. A continuación se muestra la lista:

| Error | Código|
|---| ----|
|NO_CREDENTIALS |-1|
|NO_LICENSE | -2|
|NO_CAPTURE_TYPE | -3|
|REGULA_ERROR | -4|
|ID_PHOTO_NOT_FOUND | -5|
|OCR_NOT_FOUND | -6|
|ID_NOT_FOUND | -7|
|ERROR_LICENSE | -8|
|ERROR_PROCESSING | -9|
|FILES_UPLOAD | -10|
|FILE_FORMAT | -11|
|BASE64 | -12|
|CARD_MATCH | -13|
|WASM_ERROR | 1|
|WASM_LICENSE | 2|
|FILE_SIZE | 3|
|INCORRECT_FILE | 4|
|UNKNOWN_ERROR | 5|
|NOT_SUPPORTED | 6|
|CAMERA_UNKNOWN_ERROR | 7|
|CAMERA_PERMISSION_DENIED | 8|
|NO_CAMERA | 9|
|INCORRECT_CAMERA_ID | 10|
|CONNECTION_ERROR | 11|
|NOT_PREPARED | 12|
|NOT_INITIALIZED | 13|
|IN_PROCESS | 14|
|ALREADY_PREPARED | 15|
|ALREADY_INITIALIZED | 16|
|TIME_OUT | 17|

El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.Regula.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.Regula.CAMERA_PERMISSION_DENIED) {
   // do something
   alert('Permiso de la cámara denegado, favor de activar los permisos');
  } else if (ex.code === FadSDK.Errors.Regula.ID_PHOTO_NOT_FOUND) {
   // restart component
   alert('Foto del rostro de la identificación no encontrada, favor de reintentar el proceso');
  } else if (ex.code === FadSDK.Errors.Regula.OCR_NOT_FOUND) {
   // restart component
   alert('OCR de la identificación no encontradO, favor de reintentar el proceso');
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```