Para algunos objetos se detallan versiones resumidas de los mismos. Estas versiones reflejan los datos devueltos por algunas funciones que no tienen en cuenta todos los atributos.

#### Bocadillo
```
{
  "id": 6,
  "images": [...],
  "ingredientes": [...],
  "nombre": "Jamaika",
  "precio": 3.55,
  "puntuacion": null,
  "valoraciones": [...]
}
```

- `id` es el identificador del bocadillo (uso interno).

- `images` es una lista de elementos tipo [`Imagen`](#imagen) correspondientes al bocadillo. Muestra únicamente las imágenes marcadas como visibles. Esta lista puede estar vacía si no hay ninguna imagen para el elemento. La primera imagen de la lista será la oficial.

- `ingredientes` es la lista de elementos tipo [`Ingrediente`](#ingrediente) correspondientes al bocadillo.

- `nombre` es el nombre del bocadillo en castellano.

- `precio` indica el precio del bocadillo.

- `puntuacion` es la media de la puntuación obtenida en las valoraciones. Si no hay puntuaciones con las que hacer la media, su valor será `null`.

- `valoraciones` es una lista de las valoraciones enviadas y aprobadas para dicho bocadillo. La estructura de cada elemento se corresponde con la del objeto [`Valoración`](#valoración). Esta lista puede estar vacía si no hay ninguna valoración para el elemento.

##### Versión resumida
```
{
  "id": 1,
  "ingredientes": [...],
  "nombre": "Bacon",
  "precio": 2.05,
  "puntuacion": null
}
```

#### Plato
```
{
  "descripcion": null,
  "id": 4,
  "images": [...],
  "nombre": "Albóndigas con tomate",
  "puntuacion": null,
  "tipo": 2,
  "valoraciones": [...]
}
```

- `descripcion` es una descripción breve del plato. Puede no existir y, por lo tanto, devolver el valor `null`.

- `id` es el identificador del plato (uso interno).

- `images` es una lista de elementos tipo [`Imagen`](#imagen) correspondientes al plato. Muestra únicamente las imágenes marcadas como visibles. Esta lista puede estar vacía si no hay ninguna imagen para el elemento. La primera imagen de la lista será la oficial.

- `nombre` es el nombre del plato en castellano.

- `precio` indica el precio del bocadillo.

- `puntuacion` es la media de la puntuación obtenida en las valoraciones. Si no hay puntuaciones con las que hacer la media, su valor será `null`.

- `tipo` indica el tipo de plato que es: primero (1), segundo (2) o postre (3).

- `valoraciones` es una lista de las valoraciones enviadas y aprobadas para dicho plato. La estructura de cada elemento se corresponde con la del objeto [`Valoración`](#valoración). Esta lista puede estar vacía si no hay ninguna valoración para el elemento.

##### Versión resumida
```
{
  "id": 3,
  "images": [...],
  "nombre": "Fruta",
  "puntuacion": null
}
```
> **Nota**: en este caso, la lista `images` contiene un único elemento, la imagen oficial para el plato (en caso de existir).

#### Otro
```
{
  "id": 4,
  "images": [...],
  "nombre": "Bocadillo de Calamares",
  "precio": 2.90,
  "puntuacion": null,
  "valoraciones": [...]
}
```

- `id` es el identificador del producto (uso interno).

- `images` es una lista de elementos tipo [`Imagen`](#imagen) correspondientes al producto. Muestra únicamente las imágenes marcadas como visibles. Esta lista puede estar vacía si no hay ninguna imagen para el elemento. La primera imagen de la lista será la oficial.

- `nombre` es el nombre del producto en castellano.

- `precio` indica el precio del producto.

- `puntuacion` es la media de la puntuación obtenida en las valoraciones. Si no hay puntuaciones con las que hacer la media, su valor será `null`.

- `valoraciones` es una lista de las valoraciones enviadas y aprobadas para dicho producto. La estructura de cada elemento se corresponde con la del objeto [`Valoración`](#valoración). Esta lista puede estar vacía si no hay ninguna valoración para el elemento.

##### Versión resumida
```
{
  "id": 1,
  "images": [...],
  "nombre": "Fanta",
  "precio": 1.00,
  "puntuacion": null
}
```
> **Nota**: en este caso, la lista `images` contiene un único elemento, la imagen oficial para el plato (en caso de existir).

#### Ingrediente
```
{
  "id": 9,
  "nombre": "bacon"
}
```

- `id` es el identificador del ingrediente (uso interno).

- `nombre` es el nombre en castellano del ingrediente.

#### Imagen
```
{
  "id": 7,
  "url": "https://server.mainu.eus/external/images/platos/7_2018-01-01--00-00-00-000.jpg"
  "usuario": {...}
}
```

- `id` es el identificador de la imagen (uso interno).

- `url` es la URL en la que se encuentra la imagen en cuestión.

- `usuario` contiene la información del usuario que ha enviado la imagen, en un objeto de tipo [`Usuario`](#usuario).

#### Valoración
```
{
  "id": 1,
  "puntuacion": 4,
  "texto": "Delicioso bocadillo, aunque echo en falta alguna salsa que lo acompañe.",
  "usuario": {...}
}
```

- `id` es el identificador de la valoración (uso interno).

- `puntuacion` es la puntuación otorgada por el autor o autora de la valoración.

- `texto` es el comentario opcional que el usuario puede añadir al enviar una valoración. Es un campo opcional, por lo que puede ser `null`.

- `usuario` contiene la información del usuario que ha realizado la valoración, en un objeto de tipo [`Usuario`](#usuario).

#### Usuario
```
{
  "foto": "https://i.imgur.com/Wc9VOaZ.png",
  "id": "0",
  "nombre": "Mainu Team",
  "verificado": 1
}
```

- `foto` es la URL donde se encuentra la foto de perfil del usuario.

- `id` es el identificador del usuario (uso interno).

- `nombre` es el nombre completo del usuario.

- `verificado` indica si es un usuario verificado o no.
