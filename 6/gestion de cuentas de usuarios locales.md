useradd username: crea un usuario llamado username y todo lo que conlleva como directorio de inicio, direccion de la cuenta y grupo privado

useradd --help: muestra las opciones basicas para sobreescribir los valores predeterminados
    * asigna el primer UID libre mayor o igual a 1000 a no ser que se especifique un UID con la opcion -u

usermod: se pueden utilizar las mismas opciones que en el comando anterior

las opciones predeterminadas se establecen en el archivo /etc/login.defs

opciones del comando usermod:

-a, --append:	Se utiliza con la opcion -G para agregar los grupos complementarios al conjunto actual de membresias de grupo del usuario en lugar de reemplazar el conjunto de grupos complementarios con un nuevo conjunto.

-c, --comment COMMENT:	Agregar el texto COMMENT en el campo de comentarios.
-d, --home HOME_DIR:	Especificar un directorio de inicio para la cuenta de usuario.
-g, --gid GROUP:	Especificar el grupo principal para la cuenta de usuario.
-G, --groups GROUPS:	Especificar una lista de grupos complementarios separados por comas para la cuenta de usuario.
-L, --lock:	Bloquear la cuenta de usuario.
-m, --move-home:	Mover el directorio de inicio del usuario a una nueva ubicacion. Debe usarlo con la opcion -d.
-s, --shell SHELL:	Especificar una shell de inicio de sesion particular para la cuenta de usuario.
-U, --unlock:	Desbloquear la cuenta de usuario.

# eliminacion de usuarios desde la linea de comandos
userdel username: elimina al usuario pero deja el directorio de inicio de este intacto
userdel -r username: elimina al usuario y a su directorio de inicio

AVISO:

Cuando elimina un usuario sin especificar la opcion userdel -r, los archivos del usuario ahora son propiedad de un UID no asignado. Si crea un usuario y a ese usuario se le asigna el UID del usuario eliminado, la nueva cuenta sera propietaria de esos archivos, lo que supone un riesgo para la seguridad. Por lo general, las politicas de seguridad de la organizacion no permiten la eliminacion de cuentas de usuario y, en cambio, bloquean su uso para evitar este escenario.

# configuracion de contraseñas desde la linea de comandos

passwd username: define la contraseña inicial o cambia la existente

ejemplo:

[root@host ~]# passwd user01
Changing password for user user01.
New password: redhat
BAD PASSWORD: The password is shorter than 8 characters
Retype new password: redhat
passwd: all authentication tokens updated successfully.
[root@host ~]#

# rangos de UID
0: el UID de la cuenta del superusuario
1-200: UID de la cuenta del sistema asignados estaticamente a los procesos del sistema
201-999: UID asignados a procesos del sistema que no poseen archivos en este sistema
1000+: el rango UID para asignar usuarios regulares sin privilegios
