Welcome to the Django-en-Yosemite wiki!

Para poder preparar nuestro equipo para desarrollar en Django es necesario **instalar Xcode**, se puede descargar de AppStore directamente o descargarlo en [Xcode](https://developer.apple.com/osx/).

De ser necesario configuramos la ruta de Xcode con el siguiente comando:
xcode-select --switch /path/de/xcode.app (Generalmente el path es: /Applications/Xcode.app).

**Instalar XQuartz** (No indispensable) se podria necesitar el servidor X11 que ya no se incluye en Yosemite ([Leer aqui](http://support.apple.com/es-es/HT5293)) pero se lo puede obtener instalando [XQuartz](http://xquartz.macosforge.org/landing/).

Realizado estos pasos deberemos instalar un gestor de paquetes como Homebrew ([Leer Aqui](http://brew.sh/index_es.html)), para ello se puede ejecutar la siguiente linea:
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

Instalar [PIP](https://pip.pypa.io/en/latest/) gestor de paquetes para phyton con la siguiente linea:
sudo easy_install pip

Ahora es recomendable instalar herramientas que te permitan crear entornos virtuales como [virtualenv](https://virtualenv.pypa.io/en/latest/) o [virtualenvwrapper](https://virtualenvwrapper.readthedocs.org/en/latest/).
Para instalar virtualenv: pip install virtualenv

Luego de crear un entorno virtual y activarlo, debemos instalar las diferentes dependencias por ejemplo:
pip install psycopg2

**Instalar PostgreSQL:**
brew install postgresql
_[Más información](https://gist.github.com/lxneng/741932)_

Para tener postgresql inicio launchd al iniciar la sesión:
ln -sfv /usr/local/opt/postgresql/*plist ~/Library/LaunchAgents

Luego de cargar postgres:
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist

**Para correr la base de datos:**
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start &
Crear un usuario en Postgres:
createuser --no-createrole --createdb --pwprompt UsuarioConElMismoNombreDeMacOSX

**Instalar PgAdmin3:**
Descargar dmg desde [aquí](http://www.pgadmin.org/download/macosx.php)

