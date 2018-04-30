La API de MainU hace uso de una serie de librerías/módulos de Python 3.x:
```
pip3 install requests
pip3 install sqlalchemy
pip3 install mysqlclient
pip3 install flask
pip3 install simplejson
pip3 install google-auth
pip3 install Flask-HTTPAuth
```
La instalación de SQLAlchemy puede dar problemas en entornos Windows. Si se da el caso, descargar de la [web oficial](https://www.sqlalchemy.org/download.html), descomprimir e instalar usando `py setup.py install`.

> **Nota**: estos módulos solo se requieren cuando se está probando el código de la propia API (para añadir nuevas funcionalidades o mejorarla). Si lo que quieres es utilizar la API para desarrollar otras aplicaciones, haciendo uso de las funciones que ofrece, no necesitas nada de esto (te interesará más [este apartado](https://github.com/mainu4u/MainuAPI/wiki/Acceso-a-la-API)).