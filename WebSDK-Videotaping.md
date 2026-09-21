# WebSDK-Videotaping

Para iniciar un proceso de videograbación a través del SDK, invocar el método `startVideotaping()`.

```js
const response = await FAD_SDK.startVideotaping( legend, identifications, configuration );
```
> :information_source: NOTA: 
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.

## Parámetros de entrada
| Parámetro        | Requerido    | Descripción |
| -----------      |  ----------  | -------   |
| legend        | Sí  | Leyenda de aceptación que deberá ser leída por el usuario  | 
| identifications        | Sí  | Arreglo de las identificaciones que se solicitarán al inicio del proceso | 
| configuration        | No  | Objecto con las propiedades que desean ser personalizadas como pueden ser cuestiones de comportamiento o de estilo  | 


### Identificaciones

El parámetro `identifications` es un arreglo para indicarle al módulo qué identificaciones deben solicitarse. Cada elemento de este arreglo debe tener la siguiente estructura:
```js
{
	name: FadSDK.Constants.Videotaping.IdsAllowed.ID_MEX_FRONT, // Identificación requerida
	title: 'Frente' // Cadena que se mostrará en la vista al solicitar la identifacación
}
```

La porpiedad `name` puede tener uno de los siguientes valores:

```js
// Para frente de identificación mexicana
FadSDK.Constants.Videotaping.IdsAllowed.ID_MEX_FRONT;
//o para reverso de identificación mexicana
FadSDK.Constants.Videotaping.IdsAllowed.ID_MEX_BACK;
// o para pasaporte mexicano
FadSDK.Constants.Videotaping.IdsAllowed.ID_PASSPORT;
```

> Ejemplo:
>
> ```js
> const IDENTIFICATIONS = [
>   { name: FadSDK.Constants.Videotaping.IdsAllowed.ID_MEX_FRONT, title: 'Frente' },
>   { name: FadSDK.Constants.Videotaping.IdsAllowed.ID_MEX_BACK, title: 'Reverso' },
>  ];
> 
> const videotapingResponse = await FAD_SDK.startVideotaping(LEGEND, IDENTIFICATIONS, CONFIGURATION);
> ```

## Respuesta 

Si el proceso concluye satisfactoriamente, se devolverá una respuesta con una estructura similar a la que se muestra a continuación:

```ts
{
	event: FadSDK.Constants.EventModule,
	data: {
		video: Blob;
		startSecond: number;
		selfie?: string;
		selfieId?: string[];
	}
}
```
## Errores

Durante el proceso de Videograbación, se pueden generar diversos errores. A continuación se muestra la lista:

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
|  TEACHABLE_MACHINE_LOAD_FAIL |  -9 |
|  TENSORFLOW_LOAD_FAIL |  -10 |
|  MEDIA_RECORDER_NOT_SUPPORTED |  -11 |
|  IDENTIFICATIONS_REQUIRED |  -12 |
|  NO_AUDIO |  -13 |
|  CONTEXT_SWITCH |  -14 |

El SDK provee esta lista para que los errores se manejen a través de las constantes y no de los valores númericos del error. Estas constantes pueden ser accedidas a través de `FadSDK.Errors.Videotaping.*`

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  // PRROCESS_ERROR
  console.log(ex);
  if (ex.code === FadSDK.Errors.Videotaping.NOT_ACCEPT_CAMERA_PERMISSION) {
   // do something
   alert('Cámara no soportada, intenta en otro dispositivo');
  } else {
   // restart component
   alert(JSON.stringify(ex));
  }
}
```