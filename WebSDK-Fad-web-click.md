
# WebSDK-Fad Web Click

Para el firmado de una requisición, invocar `startFadWebClick`

```js
await FAD_SDK.startFadWebClick(ticket);
```
> :information_source: NOTA: 
> Previo a esto se debe tener una instancia de `FadSDK`. Consulta [Uso](Uso) para mayor información.
> Para este cason no es necesario colocar un token al crear una instancia de _FadSDK_



## Parámetros de entrada
| Parámetro        | Requerido    | Descripción |
| -----------      |  ----------  | -------   |
| ticket        | Sí  | Ticket (cadena)  asociado con la requisición que se desea firmar | 

## Respuesta 

Cuando el proceso concluya simplemente se resolverá la promesa. No se retorna una respuesta ya que toda la información es guardada en los servidores.
## Errores

Durante el proceso es posible que se genere algún error si las respuesta por parte de los servidores no es satisfactoria; sin embargo, son poco comunes. Para estos escenarios es necesario que se obtenga el error para poder determinar la causa.

## Ejemplo para el correcto manejo de errores

```js
.
.
.
catch (ex) {
  console.error('Unexpected error: ', ex);
}
```