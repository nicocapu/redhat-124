# tabla de los permisos en archivos y directorios
Permiso/	Efecto en los archivos/	Efecto en los directorios
r (lectura)/	Puede leerse el contenido del archivo./	El contenido del directorio (nombres de archivo) puede detallarse.
w (escritura)/	Puede cambiarse el contenido del archivo./	Cualquier archivo en el directorio puede crearse o eliminarse.
x (ejecucion)/	Los archivos pueden ejecutarse como comandos./	El directorio puede convertirse en el directorio de trabajo actual. Puede ejecutar el comando cd en el, pero tambien se requiere permiso de lectura para enumerar los archivos que se encuentran alli.

# visualizacion de permisos y propiedades de archivos y directorios

ls -s: muestra informacion detallada sobre permisos y propiedad
ejemplo:
[user@host ~]$ ls -l test
-rw-rw-r--. 1 student student 0 Mar  8 17:36 test

ls -d: muestra informacion detallada sobre un directorio no sobre su contenido
ejemplo:
[user@host ~]$ ls -ld /home
drwxr-xr-x. 5 root root 4096 Feb 31 22:00 /home

-: es un archivo regular
d: directorio
l: enlace simbolico
c: es un arhivo de dispositivo de caracteres
b: es un archivo de dispositivo de bloque
p: es un archivo de tuberia nombrado
s: es un archivo de socket local