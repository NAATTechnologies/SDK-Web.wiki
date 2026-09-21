# WebSDK-Capture-id&A

Para iniciar un proceso de Capture-id&A a través del SDK, invocar el método `startAcuant()`.

```js
const response = await FAD_SDK.startAcuant(
	credentials,
	idData,
	idPhoto,
	configuration
);
```

> :information_source: NOTA:
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada

| Parámetro     | Requerido | Descripción                                                                                                        |
| ------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| credentials   | Sí        | Credenciales de la licencia para usar Capture-id&A                                                                       |
| idData        | Sí        | Indica si se requiere agregar el OCR a la respuesta final                                                          |
| idPhoto       | Sí        | Indica si se requiere agregar la imagen del recorte de la cara, sólo funciona si idData es true                    |
| configuration | No        | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo |

## Credenciales
Solicita al equipo de tecnología de Na-at Technologies una licencia de Capture-id&A asociada a tu proyecto.


La estructura de las credenciales proporcionadas al módulo deben tener la siguiente estructura:
```js
{
 passiveUsername: 'XXXXXXXXXXXXXXXXXXXXXXXXX',
 passivePassword: 'XXXXXXXXXXXXXXXXXXXXXXXXX',
 passiveSubscriptionId: 'XXXXXXXXXXXXXXXXXXXXXXXXX',
 acasEndpoint: 'XXXXXXXXXXXXXXXXXXXXXXXXX',
 livenessEndpoint: 'XXXXXXXXXXXXXXXXXXXXXXXXX',
 assureidEndpoint: 'XXXXXXXXXXXXXXXXXXXXXXXXX',
};
```
Esta licencia es la que se ocuparán el apartado de _credentials_ del ejemplo.
## Respuesta

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación.

> Toma en cuenta que puede que alguna de las propiedades mostradas a continuación no se haya podido extraer debido a la la calidad de la imágen, brillo, sombra o porque el dato no se encuentre al procesar las imágenes, .

```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		id: {
			front: {
				image: {
					data: string;
					width: number;
					height: number;
				},
				glare: number;
				dpi: number;
				cardType: AcuantCardType;
				sharpness: number;
				moire: string;
				moireraw: string;
			},
			back: {
				image: {
					data: string;
					width: number;
					height: number;
				},
				glare: number;
				dpi: number;
				cardType: number;
				sharpness: number;
				moire: string;
				moireraw: string;
			}
		}


		idData: {
			ocr: {
				address?: string;
				addressCity?: string;
				addressLine1?: string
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
			},
			validation: {
				documentExpired?: string;
				barcodeRead?: string;
				birthDateValid?: string;
				documentClassification?: string;
				expirationDateValid?: string;
				imageTamperingCheck?: string;
				issueDateValid?: string;
				physicalDocumentPresence?: string;
				visiblePattern1?: string;
				visiblePattern2?: string;
				visiblePattern3?: string;
				visiblePattern4?: string;
				visiblePattern5?: string;
				visiblePattern6?: string;
			},
			dataFields: [
				{
					Value: string;
					Key: string;
					Type: string;
				},
				...
			]
			fields: [
				{
					Value: string;
					Key: string;
					Type: string;
				},
				...
			]
			alerts: [
				{
					Actions: string;
					DataFieldReferences: string[];
					Description: string;
					Disposition: string;
					FieldReferences: string[];
					Id: string;
					ImageReferences: string[];
					Information: string;
					Key: string;
					Model: string;
					Name: string;
					RegionReferences: string[];
					Result: number;
				},
				...
			]
			classification: {
				mode?: number,
				orientationChanged?: boolean,
				presentationChanged?: boolean;
				type?: {
					class?: number;
					classCode?: string;
					className?: string;
					countryCode?: string;
					geographicRegions?: string[];
					isGeneric?: boolean;
					issue?: string;
					issueType?: string;
					issuerType?: number;
					issuerCode?: string;
					issuerName?: string;
					keesingCode?: string;
					name?: string;
					size?: number;
				},
				classificationDetails?: {
					front?: {
						class?: number;
						classCode?: string;
						className?: string;
						countryCode?: string;
						geographicRegions?: string[];
						isGeneric?: boolean;
						issue?: string;
						issueType?: string;
						issuerType?: number;
						issuerCode?: string;
						issuerName?: string;
						keesingCode?: string;
						name?: string;
						size?: number;

					},
					back?: {
						class?: number;
						classCode?: string;
						className?: string;
						countryCode?: string;
						geographicRegions?: string[];
						isGeneric?: boolean;
						issue?: string;
						issueType?: string;
						issuerType?: number;
						issuerCode?: string;
						issuerName?: string;
						keesingCode?: string;
						name?: string;
						size?: number;

					}
				}
			},
			result: string;
		}
		idPhoto: 'data:image/png;base64,iVBORw0KG...',
		documentInstance: string;

	}

}
```

## Errores

Durante el proceso de Capture-id&A, se pueden generar diversos errores. A continuación se muestra la lista:

| Error                           | Código |
| ------------------------------- | ------ |
| REQUIRED_CREDENTIALS            | -1     |
| FAIL_INITIALIZATION             | -2     |
| UNSUPPORTED_CAMERA              | -3     |
| FAIL_INITIALIZATION_CAMERA_UI   | -4     |
| FAIL_CREATION_INSTANCE_DOCUMENT | -5     |
| FAIL_UPLOAD_IMAGE               | -6     |
| FAIL_GET_OCR                    | -7     |
| FAIL_GET_FACE_IMAGE             | -8     |
| FACE_IMAGE_URL_NOT_FOUND        | -9     |
| FACE_IMAGE_NOT_FOUND            | -10    |
| RESOURCES_COULD_NOT_BE_LOADED   | -11    |
| UNEXPECTED_ACUANT_ERROR         | -12    |
| UNSUPPORTED_IMAGE               | -13    |
| IMAGE_BLURRY                    | -14    |
| DIFFERENT_ZONE                  | -15    |
| EQUAL_SIDE                      | -16    |
| IMAGE_GLARED                    | -17    |
| DPI_NOT_ENOUGH                  | -18    |
| DIFFERENT_CARD_TYPE             | -19    |
| HEIC_NOT_SUPPORTED              | -20    |

El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.Acuant.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
	// PRROCESS_ERROR
	console.log(ex);
	if (ex.code === FadSDK.Errors.Acuant.UNSUPPORTED_CAMERA) {
	// do something
	alert('Cámara no soportada, intenta en otro dispositivo');
	} else if (ex.code === FadSDK.Errors.Acuant.FAIL_INITIALIZATION) {
	// restart process
	} else if (ex.code === FadSDK.Errors.Acuant.FAIL_GET_OCR) {
	// restart process
	} else if (ex.code === FadSDK.Errors.Acuant.FAIL_GET_FACE_IMAGE) {
	// restart process
	} else if (ex.code === FadSDK.Errors.Acuant.FACE_IMAGE_URL_NOT_FOUND) {
	// restart process
	} else if (ex.code === FadSDK.Errors.Acuant.FACE_IMAGE_NOT_FOUND) {
	// restart the process
	} else {
		// restart process
		alert(JSON.stringify(ex));
	}
}
```
