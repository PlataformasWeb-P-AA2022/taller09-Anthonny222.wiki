# Frameworks de ambiente web

**Ventajas**

* Reducción de tiempo y costes
* Reutilización de código
* El desarrollo se limita a lo especifico y necesitado en dicha pagina web
* Generar código fuente más limpio
* Comunidad muy activa
* 

**Desventajas**

* Cantidad infinita de frameworks y no saber cual puede servir
* Sobrecarga de Código
* Frameworks con limita licencia
* Dependencia de un solo fabricante y/o comunidad
* Periodo de adaptación 

### Symfony 4

1. Crear un directorio **lib/vendor** dentro del proyecto en cuestión
2. Descargar el archivo correspondiente a la versión que va a utilizar
3. Descomprimir el archivo en la ruta del proyecto renombrando a **symfony**

**ORM USADO:** Symfony Standard Edition

### Laravel

1. Instalar [Composer](https://laratutorials.com/install-composer-windows-10-xampp/) en Windows 10
2. Digitar el siguiente comando en el cmd 
* composer global requiere "laravel / installer"
* composer create-project –prefer-dist laravel / laravel Project_name: este comando instalará Laravel y otras dependencias y también generará la clave ANSI
3. Crear base de datos para el proyecto, en este caso phpMyAdmin
4. Actualizar archivos .Env
APP_NAME = Laravel 

APP_ENV = local 

APP_KEY=base64:TJ9Sob7KFPhL5XkqT+TyQux3x7UbW08QLb0xtirLWSs= 

APP_DEBUG = verdadero 

APP_URL = http: //127.0.0.1: 8000 

LOG_CHANNEL = pila 

LOG_LEVEL = depurar 

DB_CONNECTION = mysql 

DB_HOST = 127.0.0.1 

DB_PORT = 3306 

DB_DATABASE = primer nivel 

DB_USERNAME = raíz 

DB_PASSWORD = 

5. Migrar la base de Datos
* php artisan migrate
6. Iniciar el servidor de desarrollo
* php artisan serve

**ORM USADO:** Eloquent ORM

### CodeIgniter

1. [Descargar](https://www.codeigniter.com/download) CodeIgniter y descomprimir el archivo
2. Subir el paquete al servidor
* En caso de usar Xampp solo se debera copiar la carpeta con los archivos de CodeIgniter en el directorio del servidor
3. Configurar la URL base de la aplicación web
* entramos en **http://localhost/directorio_codeigniter**
4. Configurar la base de datos
* se debe configurar el archivo system/application/config/database.php con los parametros a usar

**ORM USADO:** Eloquent ORM

### Ruby on rails

1. [Descargar](https://rubyinstaller.org/downloads/) el paquete de ruby correspondiente
2. Instalar el paquete
3. Se puede comprobar la instalacion con el comando **ruby -v**
4. Instalar Rails 6 con el comando **gem install rails**
5. Verificar la instalación con el comando **rails -v**
6. Instalar gema bundler con el comando **gem install bundler**
7. [Descargar](https://nodejs.org/en/download/) Node.js
8. Instalar Node.js
9. Instalar Yarn con el comando **npm install --global yarn**
10. Crear una app de prueba con el comando **rails new proyecto**
* cd proyecto
11. Abrir el proyecto en cualquier editor de texto
* buscar el archivo **Gemfile** y buscar la linea "gem 'sqlite3', '~> 1.4'" se reeemplaza por "gem 'sqlite3'"
12. Ejecutar el el comando **bundle** para actualizar los cambios
13. Instalar Webpack con el comando **rails webpacker:install**
14. Ejecutar rails con el comando **rails s**  

**ORM USADO:** ActiveRecord