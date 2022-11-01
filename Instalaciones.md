# **[Instalar paquetes de forma global ]**

(https://lenguajejs.com/npm/introduccion/instalaciones-globales/#instalar-paquetes-de-forma-global)
Para instalar paquetes con NPM sin asociarlos a un proyecto deberemos utilizar el flag --global o -g. Esto indicará a NPM que el paquete debe ser instalado en el sistema y estará disponible para los usuarios del sistema, sin necesidad de tenerlo como dependencia del proyecto:

$ npm install -g parrotsay

Con esto, NPM habrá instalado todos los archivos necesarios en la ruta «prefijo» global, que habitualmente es /usr. De esta forma, todos los archivos del paquete parrotsay se guardan en /usr/lib/node_modules/parrotsay/, mientras que los archivos ejecutables se guardan en /usr/bin, más especificamente, un enlace simbólico al ejecutable de node de la primera carpeta mencionada.

Una vez instalado, podemos escribir lo siguiente para ejecutar parrotsay:

$ parrotsay lenguajejs.com

Lo que nos mostrará la siguiente salida:

parrotsay command NPM package

## **Cuidado con las instalaciones globales. **

A priori, puede parecer muy interesante instalar paquetes de forma global pero puede tener ciertas implicaciones. Si realizas una instalación global de un paquete asegurate de que:

A) Se trate de un paquete de línea de comandos.
B) El paquete es para uso individual y no requiere estar ligado a un proyecto.
C) Si el paquete se utiliza en un proyecto, cada usuario que descargue el proyecto debe instalarlo de forma manual, por lo que asegurate de tener una razón de peso para no asociarlo como una dependencia del proyecto.

En nuestro caso hemos instalado el paquete [parrotsay](https://github.com/matheuss/parrotsay), que simplemente es una utilidad de línea de comandos, que nos muestra el [loro del meme](https://cultofthepartyparrot.com/) en una terminal, al estilo de la famosa utilidad de Linux [cowsay](https://es.wikipedia.org/wiki/Cowsay). Al ser una utilidad del sistema, que no tiene relación directa con un proyecto, es seguro instalarlo como paquete global.