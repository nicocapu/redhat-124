entrada estandar, salida estandar y error estandar:
un programa en proceso o en ejecucion lee la entrada y escribe la salida.
un proceso usa canales numerados denominados "descriptores de archivo" para recibir entradas y enviar salidas.
todos los procesos empiezan con almenos 3 descriptores de archivos:
* la entrada estandar(canal 0)
* la salida estandar(canal 1)
* error estandar(canal 2 ): se encarga de enviar los mensajes de error

canales: 

* canal:0 ; nombre: stdin; desripcion: entrada estandar; conexion: teclado; uso: solo lectura

* canal:1 ; nombre: stdout; desripcion: salida estandar; conexion: terminal; uso: solo escritura

* canal:2 ; nombre: stderr; desripcion: error estandar; conexion: terminal; uso: solo escritura

* canal: mas de 3 ; nombre: "filename"; desripcion: otros archivos; conexion: ninguno; uso: lectura, escritura o ambas

redireccionamiento de la salida a un archivo:

en lugar de obtener le entrada del teclado o enviar la salida o errores a la terminal. el proceso puede leer o escribir en los archivos, gracias a la redireccion se pueden guardar los mensajes en una  archivo en lugar de mostrar la salida en la terminal. tambien se puede usar para descartar la salida o errores, de manera que no se muestren en el terminal ni se guarden.

esto se logra redireccionando un proceso stdout al archivo /dev/null, si se redirigea otro archivo se sobreescribe ese archivo para escribir la terminal y si se redirige a un archivo inexistente lo crea

operadores de redireccionamiento de la salida:

* > file: redirigir stdout para sobreescribir un archivo
* >> file: redirigir un stdout para agregar a un archivo
* 2> file: redirigir stderr para sobreescribir un archivo
* 2> /dev/null: descartar mensajes de error stderr mediante el redireccionamiento a /dev/null
* > file 2>&1: redirigir stdout y stderr para sobreescribir el mismo archivo
* &> file: redirigir stdout y stderr para sobreescribir el mismo archivo
* >> file 2>&1: redirigir stdout y stderr para agregar al mismo archivo
* &>> file: redirigir stdout y stderr para agregar al mismo archivo

IMPORTANTE: el orden de las operaciones de redireccionamiento es importante
ejemplo:
> output.log 2>&1: redirige la salida estandar al archivo output.log y luego redirige el error estandar al mismo lugar

 2>&1 > output.log: esta secuencia redirige  los mensajes de error estandar al lugar predeterminado para la salida estandar(terminal) y luego redirige solo la salida estandar al archivo output.log

 ejemplos de redireccionamiento de salidas:

 * Guarde una marca de tiempo en el archivo /tmp/saved-timestamp para su posterior consulta.

[user@host ~]$ date > /tmp/saved-timestamp

* Copie las ultimas 100 lineas del archivo /var/log/secure a otro archivo /tmp/last-100-log-secure.

[user@host ~]$ tail -n 100 /var/log/secure > /tmp/last-100-log-secure

* Concatenar los cuatro archivos step en un archivo en el directorio tmp.

[user@host ~]$ cat step1.sh step2.log step3 step4 > /tmp/all-four-steps-in-one

* Enumere los nombres de archivo regulares y ocultos del directorio de inicio y guarde la salida en el archivo my-file-names.

[user@host ~]$ ls -a > my-file-names

* Agregue una linea al archivo existente /tmp/many-lines-of-information.

[user@host ~]$ echo "new line of information" >> /tmp/many-lines-of-information

ejemplos redireccionamiento de errores:

* Redirija los errores desde el comando find al archivo /tmp/errors al visualizar la salida de un comando normal en el terminal.

[user@host ~]$ find /etc -name passwd 2> /tmp/errors

* Guarde la salida de un proceso en el archivo /tmp/output y los mensajes de error en el archivo /tmp/errors.

[user@host ~]$ find /etc -name passwd > /tmp/output 2> /tmp/errors

* Guarde la salida de un proceso en el archivo /tmp/output y descarte los mensajes de error.

[user@host ~]$ find /etc -name passwd > /tmp/output 2> /dev/null

* Almacene la salida y los errores generados en forma conjunta en el archivo /tmp/all-message-output.

[user@host ~]$ find /etc -name passwd &> /tmp/all-message-output

* Adjunte la salida y los errores generados en el archivo /tmp/all-message-output.

[user@host ~]$ find /etc -name passwd >> /tmp/all-message-output 2>&1

construccion de tuberias:

una tuberia es una secuencia de 1 o mas comandos separados por la barra vertical(|) una tuberia conecta la salida estandar del primer comando con la entrada estandar del segundo comando

ejemplos de tuberias:

* Redireccione la salida del comando ls al comando less para mostrarla en la terminal de a una pantalla por vez.

[user@host ~]$ ls -l /usr/bin | less
* Redireccione la salida del comando ls al comando wc -l, que cuenta la cantidad de líneas recibidas de ls y las imprime en la terminal.

[user@host ~]$ ls | wc -l

* Redirija la salida del comando ls -t al comando head para mostrar las primeras 10 líneas, con el resultado final redirigido al archivo /tmp/first-ten-changed-files.

[user@host ~]$ ls -t | head -n 10 > /tmp/first-ten-changed-files

tuberias redireccion y anexion a un archivo:

cuando el redireccionamiento se combina con una tuberia  la shell configura toda la tuberia primero y luego redirige la entrada/salida, si usas el redireccionamiento de la salida en el medio de una tuberia la salida ira al archivo y no al siguiente comando de la tuberia

ejemplo:

[user@host ~]$ ls > /tmp/saved-output | less

tuberias T: 
se utilizan para superar la limitacion anterior, en una tuberia T copia la entrada estandar a la salida estandar y ademas redirige la salida estandar a los archivos asignados como argumentos para el comando.

ejemplos tuberia en T:

* se redirige la salida del comando ls al archivo /tmp/saved-output y se la pasa al comando less, para que se muestre en el terminal de a una pantalla por vez.

[user@host ~]$ ls -l | tee /tmp/saved-output | less

* Si usa el comando tee al final de una tubería, el terminal muestra la salida de los comandos en la tubería y la guarda en un archivo al mismo tiempo.

[user@host ~]$ ls -t | head -n 10 | tee /tmp/ten-last-changed-files

* Use el comando tee con la opción -a para anexar el contenido a un archivo en lugar de sobrescribirlo.

[user@host ~]$ ls -l | tee -a /tmp/append-files