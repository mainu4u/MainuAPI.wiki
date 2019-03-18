#### /bocadillos
**methods=[GET]**

Devuelve la lista de bocadillos en formato `JSON`. No necesita ningún parámetro. Cada elemento tiene la estructura de la [versión resumida de un objeto `Bocadillo`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#bocadillo).

#### /bocadillos/\<id\>
**methods=[GET] parámetros=[id]**

Devuelve la información asociada a un bocadillo en formato `JSON`. Se le ha de pasar como parámetro el `id` del bocadillo que se quiere solicitar (en caso de no pasarle este parámetro o de pasarle un `id` inexistente, se devolverá un error). La estructura que se devuelve es la correspondiente a un objeto [`Bocadillo`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#bocadillo).

#### /menu
**methods=[GET]**

Devuelve el menú del día en formato `JSON`. No necesita ningún parámetro. Consiste en un diccionario de tres listas:
```
{
  "postre": [...],
  "primeros": [...],
  "segundos": [...]
}
```
Por lo general, el postre sólo contendrá un elemento, pero se devuelve igualmente una lista, como en los otros dos casos. Cada elemento dentro de estas listas tiene la estructura de la [versión resumida de un objeto `Plato`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#plato).

#### /menu/\<id\>
**methods=[GET] parámetros=[id]**

Devuelve la información asociada a un plato en formato `JSON`. Se le ha de pasar como parámetro el `id` del plato que se quiere solicitar (en caso de no pasarle este parámetro o de pasarle un `id` inexistente, se devolverá un error). La estructura que se devuelve es la correspondiente a un objeto [`Plato`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#plato).

#### /otros
**methods=[GET]**

Devuelve la lista de otros productos (bebidas, raciones...) en formato `JSON`. No necesita ningún parámetro. Cada elemento dentro de estas listas tiene la estructura de la [versión resumida de un objeto `Otro`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#otro).

#### /otros/\<id\>
**methods=[GET] parámetros=[id]**

Devuelve la información asociada a un producto de la categoría *Otros* en formato `JSON`. Se le ha de pasar como parámetro el `id` del producto que se quiere solicitar (en caso de no pasarle este parámetro o de pasarle un `id` inexistente, se devolverá un error). La estructura que se devuelve es la correspondiente a un objeto [`Otro`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#otro).

#### /ingredientes
**methods=[GET]**

Devuelve la lista de todos los ingredientes disponibles en formato `JSON`. No necesita ningún parámetro. Cada elemento dentro de estas listas tiene la estructura de un objeto [`Ingrediente`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#ingrediente).

#### /last_update/\<type\>
**methods=[GET] parámetros=[type]**

Devuelve la última fecha de modificación de una lista de elementos del tipo `type` que se indique en formato `JSON` en la forma `%Y-%m-%d %H:%M:%S`. Por ejemplo:
```
2018-03-01 17:29:46
```

#### /last_update/\<type\>/\<id\>
**methods=[GET] parámetros=[type, id]**

Método similar al anterior, pero para un elemento concreto en lugar de la lista, indicado por el `id` que se le debe pasar como parámetro.

#### /add_valoracion/\<type\>/\<id\>
**methods=[POST] parámetros=[type, id]**

Recibe, en formato `JSON`, una nueva valoración a añadir en un tipo de elemento indicado por `type`, definido por `id`. El formato en el que se envía la valoración varía del tipo de objeto [`Valoración`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#valoración), ya que no se envía el identificador de usuario de forma directa ni existe todavía un `id` de valoración. Por ello, la forma de enviar una valoración que se desee añadir es la siguiente:
```
{
  "valoración": {
      "puntuacion": 3.5,
      "texto": "Esta es una valoración de prueba"
      }
  "idToken": {...}
}
```
El `idToken` sirve para garantizar la autenticidad del usuario que está realizando la valoración (más información [aquí](https://developers.google.com/android/reference/com/google/android/gms/auth/api/credentials/IdToken)).

#### /valoracion/\<type\>/\<id\>
**methods=[POST] parámetros=[type, id]**

Devuelve, si existe y en formato `JSON`, una valoración de un tipo de elemento indicado por `type`, definido por `id`, realizada por un usuario concreto. El formato en el que se envía la valoración varía del tipo de objeto [`Valoración`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#valoración), ya que no se envía el identificador de usuario. Por ello, la valoración recibida tiene la siguiente forma:
```
{
  "id": 1,
  "puntuacion": 4,
  "texto": "Delicioso bocadillo, aunque echo en falta alguna salsa que lo acompañe."
}
```
Si no se encuentra ninguna valoración para este elemento y usuario, en lugar de lo anterior se devolverá `False`. El cliente deberá enviar, en formato `JSON`, el `idToken` del usuario (no se enviará el `id` de usuario en texto plano):
```
{
  "idToken": {...}
}
```

#### /delete_val/\<type\>/\<id\> 
**methods=[POST] parámetros=[type, id]**

**`EXPERIMENTAL`** `Esta función se encuentra en proceso de desarrollo`

Permite que un usuario elimine su propia valoración. Se le debe pasar como parámetro el tipo (`type`) del elemento al que pertenece la valoración (`bocadillos`, `menu` u `otros`) y el `id` de la valoración. El cliente deberá enviar, en formato `JSON`, el `idToken` del usuario (no se enviará el `id` de usuario en texto plano):

```
{
  "idToken": {...}
}
```

#### /report
**methods=[POST]**

Espera recibir, en formato JSON, el comentario, sugerencia o error de un usuario, de la siguiente forma:
```
{
  "report": "Me gusta mucho la interfaz"
}
```