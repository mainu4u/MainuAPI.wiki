Estas funciones requieren autenticación y se describen a continuación a modo informativo, pero el acceso a las mismas no es público por motivos de seguridad.

#### /update/\<type\>
**methods=[GET] parámetros=[type]**

Actualiza la última fecha de modificación de una lista de elementos del tipo `type` que se indica como parámetro. No se debe especificar nada más, ya que el método asigna como *timestamp* el momento en el que es llamado.

#### /update/\<type\>/\<id\>
**methods=[GET] parámetros=[type, id]**

Método similar al anterior, pero para un elemento concreto en lugar de la lista, indicado por el `id` que se le debe pasar como parámetro.

#### /valoraciones
**methods=[GET]**

Devuelve la lista de valoraciones marcadas como no visibles en formato `JSON`, siendo cada objeto del tipo [`Valoración`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#valoración), con un campo adicional indicando el tipo (`type`). El objetivo es realizar la moderación de estas valoraciones.

#### /update_val/\<type\>/\<id\>
**methods=[GET] parámetros=[type, id] query=[action]**

Actualiza el estado de una valoración. Se le debe pasar como parámetro el tipo (`type`) del elemento al que pertenece la valoración (`bocadillos`, `menu` u `otros`) y el `id` de la valoración. Además, en el *query string* se le debe indicar la acción (`delete` para eliminarla del sistema o `visible` para hacerla visible). Ejemplos de uso correcto:
```
https://api.mainu.eus/update_val/bocadillos/54?action=delete
https://api.mainu.eus/update_val/menu/7?action=visible
```
Ejemplos de uso incorrecto:
```
https://api.mainu.eus/update_val/otros/17?visible
https://api.mainu.eus/update_val/17/otros?actions=visible
```

#### /imagenes
**methods=[GET]**

Devuelve la lista de URLs de imágenes marcadas como no visibles en formato `JSON`, siendo cada objeto del tipo [`Imagen`](https://github.com/mainu4u/MainuAPI/wiki/Objetos#imagen), con un campo adicional indicando el tipo (`type`). El objetivo es realizar la moderación de estas imágenes.

#### /update_img/\<type\>/\<id\>
**methods=[GET] parámetros=[type, id] query=[action]**

Actualiza el estado de una imagen. Se le debe pasar como parámetro el tipo (`type`) del elemento al que pertenece la imagen (`bocadillos`, `menu` u `otros`) y el `id`. Además, en el *query string* se le debe indicar la acción (`delete` para eliminarla del sistema o `visible` para hacerla visible).

#### /reports
**methods=[GET]**

Devuelve la lista de sugerencias y errores reportados por los usuarios, indicando nombre y contenido de la siguiente forma:
```
{
  "contenido": "El vaso para llevar se rompe", 
  "nombre": "2018-04-26--15-27-40"
}
```
El `nombre` realmente indica la fecha en la que se ha almacenado el reporte y sirve para identificar de forma unívoca cada sugerencia/error.

#### /update_img/\<rep\>
**methods=[GET] parámetros=[rep]**

Marca un reporte como leído, evitando que se vuelva a mostrar en la lista. Se le debe pasar como parámetro el nombre del reporte.

#### /platos
**methods=[GET]**

Devuelve una lista completa de los platos existentes, con el fin de poder seleccionar aquellos que deben aparecer como menú del día. Para cada plato se devuelve únicamente su `id`, su `nombre` y el `tipo` (1, 2 o 3; indicando si es un primero, segundo o postre).

#### /add_plato
**methods=[POST]**

Espera recibir, en formato `JSON`, un nuevo plato para añadir a la lista. Se debe indicar el `nombre` y el `tipo` (1, 2 o 3):
```
{
  "nombre": "Arroz con chipirones",
  "tipo": 1
}
```

#### /update_menu
**methods=[POST]**

Espera recibir, en formato `JSON`, una lista de `id`s de los platos a incluir como menú del día. Se debe especificar de la siguiente forma:
```
{
  "menu": [54, 21, 14, 20, 5, 4, 1]
}
```