# Creación de instancia

Una vez se ha importado `FadSDK` en el script deseado, se debe crear una instancia de la clase FadSDK.

```js
const FAD_SDK = new FadSDK(token, options);
```

## Parámetros del constructor

| Parámetro | Requerido | Descripción                                                                                                                                        |
| --------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| token     | Sí        | Es el token que se requiere para la autenticación del usuario. Revisa [Credenciales de Producto](Credenciales) para más información sobre el token |
|~~options.environment~~ _(deprecado)_ | No |Especifica el ambiente que será utilizado |
|options.baseUrl|No| Define la o las URLs base que usará el SDK para realizar las peticiones. **Para conocer las URLs específicas, debe consultar la documentación oficial** |
|options.metrics.requestId|No|Identificador único del proceso para obtener trazabilidad a través de métricas |
> :warning: Para FadWeb4
> Para el caso concreto de procesos que sean utilizando el producto de FadWeb4 no es necesario incluir un token al generar una instancia de _FadSDK_. Revisa el ejemplo [aquí](https://github.com/NAATTechnologies/SDK-Web/blob/master/examples/npm/src/fadweb/fadweb-example.ts) 


> :warning: DEPRECADO
> Para seleccionar el ambiente a utilizar, colocar en `options` el `environment`. Los ambientes disponibles son UATHA y PROD.
>
> Ejemplo:
>
> ```js
> const options = {
>	/**
>	* @deprecated use baseUrl instead
>	*/
> 	environment: FadSDK.getFadEnvironments().UATHA
> };
> ```

> :bulb: **NOTA:** options -> baseUrl
> Si con la misma instancia de FadSDK usa alguna combinación de módulo y uno o más productos, debe colocar las URLs para cada uno de los casos
>
> Ejemplo:
>
> ```js
> const options = {
> 	baseUrl: {
>		iframeUrl: '<iframe-url>',
>		fadWebUrl: '<fad-web-url>',
>		biometricsByStepsUrl: '<biometrics-by-steps-url>'
>	}
> }
> const FAD_SDK = new FadSDK(token, options);
> //Biomentrics by steps
> FAD_SDK.startBiometrics('<valdiation-id>'); 
> //FadWeb
> FAD_SDK.startFadWeb4('<ticket>');
> //algún módulo
> FAD_SDK.startSignature();
> ```
>
> Si solo usa módulos o un solo producto por instancia, la URL puede ser configurada como cadena
> 
> Ejemplo:
>
> ```js
> //Biomentrics by steps
> const optionsBiometrics = {
> 	baseUrl: '<biometrics-by-steps-url>'
> }
> const FAD_SDK_BIOMETRICS = new FadSDK(token, optionsBiometrics);
> FAD_SDK.startBiometrics('<valdiation-id>'); 
>
> //FadWeb
> const optionsFadWeb = {
> 	baseUrl: '<fad-web-url>'
> }
> const FAD_SDK_FAD_WEB = new FadSDK(token, optionsFadWeb);
> FAD_SDK_FAD_WEB.startFadWeb4('<ticket>');
>
> //algún módulo
> const optionsModules = {
> 	baseUrl: '<iframe-url>'
> }
> const FAD_SDK_MODULES = new FadSDK(token, optionsModules);
> FAD_SDK_MODULES.startSignature();
> ```

## Actualización de métricas
Si requiere actualizar las propiedades de las métricas entre cada proceso, haga uso del método `updateMetricsOptions()`
- Ejemplo:

```js
const options = {
 	metrics: {
		requestId: '<SOME-ID>'
	}
}
const FAD_SDK = new FadSDK(token, options);
FAD_SDK.startSignature();
FAD_SDK.updateMetricsOptions({requestId: '<ANOTHER-ID>' });
FAD_SDK.startCaptureId();
```

# Inicialización de los componentes

Una vez se tenga una instancia de `FadSDK` se puede iniciar el proceso deseado a través de un método.
Todos los procesos serán promesas por lo que para obtener el resultado del proceso es necesario esperar a que la promesa sea resuelta o, en su defecto, si se generó un error, que la promesa sea rechazada.

```js
const response = await FAD_SDK.startFadWeb4("ticket");
// use the result as yuo fit
```

> Uso de `async/await` para esperar el resultado de la promesa.

# Respuesta

En algunos procesos se puede habilitar la opción para que el usuario pueda cerrar el módulo. Ya sea que el proceso concluya satisfactoriamente o que el usuario haya cerrado el proceso, la promesa se resolverá.

Por este motivo es importante revisar qué evento detonó la resolución de la promesa. Esto se puede hacer verificando el valor de `event` que se retorna en la respuesta.
``` ts
{
	event: EventModule;
	data: T;
}
```

Si el proceso termina satisfactoriamente el valor de `event` será `FadSDK.Constants.EventModule.PROCESS_COMPLETED` pero si el proceso fue cerrado por el usuario, será `FadSDK.Constants.EventModule.MODULE_CLOSED`
# ❌ Errores

En caso de generarse un error, la promesa será rechazada y se retornará el error.

```js
 .
 .
 .
 catch (ex) {
  // Catches the error code and process as you consider
  console.error(ex);
 }

```

De forma general, la estructura devuelta en el error será la siguiente:

```js
ResponseError <T> {
  code: T
  error: string;
}

```

> :warning: Para entender a qué se refiere el código de error (_code_) es necesario consultar la lista de los códigos de error para cada módulo.

Es responsabilidad plena del desarrollador que implemente el SDK el manejo de los errores, así como las decisiones que se tomen en cada caso.

Los errores pueden contener información diferente en función del módulo, por lo que es necesario que se consulte la documentación específica para cada proceso.

# Ejemplo del código completo

```js
const FAD_SDK = new FadSDK(token, options);
try {
	const response = await FAD_SDK.startSignature();
	// use the result as yuo fit
} catch (ex) {
	// Catches the error code and process as you consider
	console.error(ex);
} finally {
	FAD_SDK.end();
}
```
