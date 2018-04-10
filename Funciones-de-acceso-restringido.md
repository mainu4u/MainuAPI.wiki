Estas funciones requieren autenticación y se describen a continuación a modo informativo, pero el acceso a las mismas no es público por motivos de seguridad.

#### /update/\<type\>
**methods=[GET] parámetros=[type]**

Actualiza la última fecha de modificación de una lista de elementos del tipo `type` que se indica como parámetro. No se debe especificar nada más, ya que el método asigna como *timestamp* el momento en el que es llamado.

#### /update/\<type\>/\<id\>
**methods=[GET] parámetros=[type, id]**

Método similar al anterior, pero para un elemento concreto en lugar de la lista, indicado por el `id` que se le debe pasar como parámetro.

#### /valoraciones/\<type\>
**methods=[GET] parámetros=[type]**

Devuelve la lista de valoraciones marcadas como no visibles en formato `JSON`, siendo cada objeto del tipo [`Valoración`](https://github.com/Gozaita/MainuAPI/wiki/Objetos#valoración). El objetivo es realizar la moderación de estas valoraciones. Se le debe pasar como parámetro el tipo (`type`) de elemento del que queremos obtener la lista (`bocadillos`, `menu` u `otros`).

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