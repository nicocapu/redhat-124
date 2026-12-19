chmod: cambia los permisos de archivo y directorio, puede interpretarse como "cambiar modo", tiene una instruccion de permiso seguida de una lista de archivos y directorios para cambio, puede establecer la instruccion de permiso de forma simbolica

ejemplo:
chmod Who/What/Which file|directory

who es la clase de usuario, como se muestra en la siguiente tabla. Si no proporciona una clase de usuario, el comando chmod usa el grupo all como predeterminado.

quien/	Conjunto/	Descripcion
u/	usuario/	El propietario del archivo.
g/	grupo/	Miembro del grupo del archivo.
o/	otros/	Usuarios que no son el propietario del archivo ni miembros del grupo del archivo.
a/	todos/	Los tres grupos anteriores.

what es el operador que modifica a Cual, como se muestra en la siguiente tabla.

Que /	Operacion /	Descripcion
+	agregar	Agrega los permisos al archivo.
-	borrar	Borra los permisos del archivo.
=	establecer exactamente	Establece exactamente los permisos proporcionados para el archivo.

which es el modo y especifica los permisos para los archivos o directorios, como se muestra en la siguiente tabla.

Cual/	Modo/	Descripcion
r/	lectura/ Acceso de lectura al archivo. Enumeracion del acceso al directorio.
w/	escritura/	Permisos de escritura en el archivo o directorio.
x/	ejecucion/	Ejecucion de los permisos del archivo. Permite ingresar al directorio y acceder a archivos y subdirectorios dentro del directorio.
X/	ejecucion especial/	Permisos de ejecucion para un directorio o permisos de ejecucion para un archivo si tiene establecido al menos uno de los bits de ejecucion.

ejemplos:

Elimine el permiso de lectura y escritura para el grupo y otros en el archivo document.pdf:

[user@host ~]$ chmod go-rw document.pdf

Agregue un permiso de ejecucion para todos en el archivo myscript.sh:

[user@host ~]$ chmod a+x myscript.sh

usando la opcion -R se pueden establecer permisos de manera recursica en todo el arbol de archivos

ejemplo;
[user@host ~]$ chmod -R g+rwx /home/user/myfolder

# como cambiar los permisos con el metodo octal

chmod ### file|directory (el caracter # representa un digito)
* como determinar cada digito
* Comience con 0.

* Para agregar permisos de lectura para este nivel de acceso, agregue 4.

* Para agregar permisos de escritura, agregue 2.

* Para agregar permisos de ejecucion, agregue 1.

ejemplo metodo octal:

* Establezca permisos de lectura y escritura para el usuario, permiso de lectura para el grupo y otros en el archivo sample.txt:

[user@host ~]$ chmod 644 sample.txt

* Establezca permisos de lectura, escritura y ejecución para usuario, permisos de lectura y ejecución para grupo y ningún permiso para otros en el directorio sampledir:

[user@host ~]$ chmod 750 sampledir

# Cambio de la propiedad de grupo o de usuario de un archivo o directorio

chown: este comando se utiliza para cambiar la propiedad de un archivo
ejemplo:
[root@host ~]# chown student app.conf

chown -R: cambia recursivamente la propiedad de un arbol de directorios completo
ejemplo:
[root@host ~]# chown -R student Pictures

chown : : se utiliza para cambiar el propietario del grupo de un archivo
ejemplos:
[root@host ~]# chown :admins Pictures

[root@host ~]# chown visitor:guests Pictures