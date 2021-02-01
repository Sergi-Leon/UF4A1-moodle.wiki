# **Documentación del Moodle en local**
### Antes de empezar con la documentación del Moodle en local, diré algunos datos que tienes que tener en cuenta antes de la instalación y configuración del Moodle en local.
## **Requerimientos necesarios para la instalación de Moodle en local**
### -La versión de XAMPP 7.0 o superior
### -La versión de Moodle 2.7 o superior
### -Tener Windows 10 64 bits
### -Tener 1GB de RAM

# **Instalación**
Para comenzar con la instalación del Moodle en local primero descargaremos el archivo del Moodle en local desde su página web oficial. Adjunto el link donde encontraréis dicho archivo que hay que descargar, en nuestro caso es la versión 3.10.1 (https://download.moodle.org/).
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura.JPG"
width="60%" height="60%"
</p>

Para continuar con la instalación del Moodle, es necesario tener la aplicación llamada "XAMPP". En el caso que no sepas como instalar la aplicación XAMPP, en mi perfil de GitHub tengo un repositorio donde explica la instalación de dicha aplicación.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura2.JPG"
width="60%" height="60%"
</p>

El siguiente paso es descomprimir el archivo que hemos descargado en la página oficial de Moodle, y la guardaremos en la carpeta de XAMPP, dentro del directorio llamado "htdocs".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura3.JPG"
width="60%" height="60%"
</p>

Luego tendrás que ejecutar la aplicación XAMPP e instalar el servicio de MySQL y el servicio de Apache. Una vez instalados, ejecutaremos dichos servicios y escribiremos en el navegador "localhost".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura4.JPG"
width="60%" height="60%"
</p>

Una vez se nos haya abierto el "localhost" en el navegador, haremos una base de datos MySQL para la instalación de Moodle. Para crear la base de datos nos dirigiremos a "Bases de datos", haremos click en "Nueva" e introduciremos un nombre para la sabes de datos (en mi caso es moodle_sergi).

**Importante: La base de datos tiene que tener el mismo nombre que la carpeta del moodle que hay dentro de la carpeta llamada "htdocs".**

<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura5.JPG"
width="60%" height="60%"
</p>

Una vez hecha la base de datos para la instalación del Moodle, buscaremos en el navegador "localhost/moodle_sergi" y nos redirigirá a la instalación del Moodle. Lo primero que nos piden es seleccionar el idioma en el que queremos instalar el Moodle.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura6.JPG"
width="60%" height="60%"
</p>

En el siguiente paso nos pedirá indicar donde tenemos instalada la base de datos. En mi caso es en "D: \ SMX 2 \ XAMPP \ mysql \ data \ moodle_sergi".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura7.JPG"
width="60%" height="60%"
</p>

A continuación nos pide que tipo de base de datos estamos usando. En mi caso es "MariaDB nativo".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura8.JPG"
width="60%" height="60%"
</p>

Ahora nos pide unos datos para que tanto el Moodle como la base de datos estén vinculados. En "servidor de la base de datos" ponemos "localhost", en "Nombre de la base de datos" escribimos el nombre que hemos asociado a nuestra base de datos (en nuestro caso es moodle_sergi), en "Usuario de la base de datos" ponemos "root", y lo que falta lo dejamos por defecto.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura9.JPG"
width="60%" height="60%"
</p>

En el siguiente paso nos pide nuestra confirmación sobre los términos de uso de la aplicación Moodle.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura10.JPG"
width="60%" height="60%"
</p>

A continuación nos mostrará todos los fallos que tenemos actualmente durante la instalación del Moodle. En mi caso tengo únicamente un fallo. A continuación explicaré como solucionarlo.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura11.JPG"
width="60%" height="60%"
</p>

Primero nos dirigiremos a la ruta "\XAMPP\php" en el explorador de archivos y seguidamente abriremos el archivo "php.ini" con un editor de texto. Una vez dentro del archivo, buscaremos "extension=php_intl.dll" y lo descomentaremos.

**En el caso que no aparezca este parámetro, lo escribiremos a mano.**

<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura12.JPG"
width="60%" height="60%"
</p>

El siguiente paso es ir debajo del bloque "intl" y escribir el parámetro "intl.default_locale = en_utf8".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura13.JPG"
width="60%" height="60%"
</p>

Debajo del bloque "intl" también tendremos que escribir más abajo del parámetro anterior, otro parámetro llamado "intl.error_level = E_WARNING".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura14.JPG"
width="60%" height="60%"
</p>

Finalmente buscaremos el parámetro "extension=intl" y lo descomentaremos. Antes de salirnos del archivo, guardaremos los cambios realizados.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura15.JPG"
width="60%" height="60%"
</p>

Después de modificar dichos parámetros, reiniciaremos el servicio Apache. Para reiniciarlo deberemos hacer click en "Stop" y luego haremos click en "Start".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura16.JPG"
width="60%" height="60%"
</p>

Cuando se haya reiniciado el servicio, volveremos donde la instalación del Moodle. Como podemos observar ya se ha solucionado el problema y lo siguiente que tenemos que hacer es hacer click en "Continuar".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura17.JPG"
width="60%" height="60%"
</p>

Como podemos observar ya ha empezado la instalación  de todos los paquetes y configuraciones del Moodle.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura18.JPG"
width="60%" height="60%"
</p>

Cuando se haya acabado dicha instalación, haremos click en "Continuar" para seguir con la instalación del Moodle.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura19.JPG"
width="60%" height="60%"
</p>

A continuación nos piden unos datos personales, algunos son obligatorios y algunos son opcionales (en mi caso he rellenado los obligatorios". Cuando hayamos introducido dichos datos, haremos click en "Actualizar información personal".
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura20.JPG"
width="60%" height="60%"
</p>

El siguiente paso es iniciar sesión en el Moodle. En mi caso en vez de salirme la pantalla para iniciar sesión, me salió una pantalla en blanco. Para solucionar esto nos dirigiremos a la ruta "XAMPP \ htdocs \ moodle_sergi \ admin \ index.php" con el explorador de archivos, y abriremos el archivo "index.php". Luego nos dirigiremos a la línea 731 y en la parte izquierda de la línea pondremos "//". Guardamos los cambios realizados y cerramos el archivo.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura21.JPG"
width="60%" height="60%"
</p>

El siguiente paso es ir a un navegador y escribir "localhost/moodle_sergi/login/index.php" e introduciremos nuestras credenciales para iniciar sesión.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura22.JPG"
width="60%" height="60%"
</p>

A continuación nos pide como nombrar nuestro Moodle (en mi caso lo nombré "Moodle SMX2 MP08").
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura23.JPG"
width="60%" height="60%"
</p>

Y finalmente tendremos nuestro Moodle instalado, configurado y listo para utilizarlo.
<p align="center">
<img src="https://github.com/Sergi-Leon/UF4A1-moodle/blob/main/Captura24.JPG"
width="60%" height="60%"
</p>