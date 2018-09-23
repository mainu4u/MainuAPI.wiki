La estructura del _workspace_ de la API es la que se muestra a continuación. Existen archivos y carpetas que no se muestran en el repositorio por motivos de seguridad o por no resultar de interés.
```
|-- README.md
|-- .gitignore
|-- main.py
|-- utils/
    |-- bocadillos.py
    |-- imagenes.py
    |-- logger.py
    |-- updates.py
    |-- usuarios.py
    |-- valoraciones.py
    |-- config.py
    |*-- .config
|-- templates/
    |-- 400.html
    |-- 404.html
    |-- 405.html
    |-- 500.html
|*-- last_updates/
|*-- log/
|*-- reports/
|*-- .trash/
* No incluidos en el respositorio
```

> **Nota**: esto solo te interesa si estás probando el código de la propia API (para añadir nuevas funcionalidades o mejorarla). Si lo que quieres es utilizar la API para desarrollar otras aplicaciones, haciendo uso de las funciones que ofrece, no necesitas nada de esto (te interesará más [este apartado](https://github.com/mainu4u/MainuAPI/wiki/Acceso-a-la-API)).