# ¿Qué hay que hacer para jugar al buscaminas?

**_Aviso antes de comenzar que explicare varios métodos de instalación que por causas que desconozco no han funcionado en mi caso pero tengo constancia de que si han funcionado en otros casos de personas ajenas a mi proyecto_**

## Extraer el ejecutable a mano desde la línea de comandos

Para extraer el ejecutable, tienes convertir todas las clases que tenían la extensión .java a la extensión .class y pasarlas a otra carpeta debajo de src/ con el nombre que tu quieras, en mi caso la he llamado buscaminas(OJO: no se tienen que borrar las clases .java por nada). Para ello he tenido que ejecutar en la terminal de VSCode el siguiente comando:

    javac -cp src/ src/*.java -d ejecutable.    

Después de este paso, toca crear con las siguientes lineas el `manifest.mf`

    Manifest-version: 1.0

    Main-Class: Principal

Puedes dejar una linea vacía después de la última linea escrita y meterlo dentro de la misma carpeta en la que se encuentran los .class, ya que si no hacemos esto, nos dará un error relacionado con el manifest (No existe manifiesto principal), O también he visto en otras fuentes que entre la primera línea y la tercera puedes poner la linea `Classpath: .`

 Al final, solo queda crear el archivo .jar con el siguiente comando:

    jar cfm (nombre del archivo).jar manifest.mf *.class

Despues de que se haya creado el archivo .jar, ya se pueden borrar los archivos .class y ya podremos ejecutarlo en nuestro cmd o en VSCode.

***

## Extraer el fichero .jar desde el entorno de desarrollo VS Code

Debemos crear una carpeta dentro de /src que será nuestro paquete, yo la he llamado buscaminas, en él meteremos todos nuestros ficheros .java
Añadiremos en la primera línea de todos los ficheros .java la línea 

    package buscaminas;

Crearemos en la carpeta raíz de nuestro proyecto el fichero  ``Manifest.txt ``

Ahora daremos F1 para que nos salga la búsqueda de VS Code y escribiremos "jar", nos tendrá que salir una opción llamada `java: Export jar...`

Si todo ha sido correcto se nos habrá generado un fichero .jar en la carpeta del proyecto. En caso contrario podéis probar a crear una carpeta en el directorio raíz de vuestro proyecto que se llame "lib/", en ella introduciremos unas [Librerías de Java](https://www.softpedia.com/get/Internet/Servers/Database-Utils/MySQL-Connector-J.shtml#download), yo recomiendo descargar la versión 8.0.22.

Luego en la pestaña de "Java Dependences" o "Java Project" según la versión accedéis al directorio

    buscaminas/Referenced Libraries

![Librerias](https://github.com/Javierboni/3-Base-Buscaminas-Github/blob/master/src/img/Libreria.PNG)

Una vez encontrado, pulsamos en el boton "+" y importamos la librería que hemos guardado en la carpeta "lib/" y volvemos a realizar el proceso anterior, de esta forma es posible que funcione el proceso

Ahora recomiendo cambiar el nombre del fichero a ``Buscaminas.jar``

***

## Cómo ejecutar el Buscaminas

Una vez extraído nuestro ejecutable . jar lo único que nos queda para ejecutarlo es escribir estos dos códigos en la ventana de comandos de Windows que encontrareis pulsando el botón Home y escribiendo cmd o Símbolo del sistema y lo tendréis listo para su uso:

    cd Desktop

    java -jar (nombre del archivo).jar

O también puedes comenzar a jugar haciendo doble click sobre el ejecutable 

**¡¡¡Listo. Ya tenéis disponible este Buscaminas para jugar!!!**