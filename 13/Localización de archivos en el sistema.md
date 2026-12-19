Búsqueda de archivos
Un administrador de sistemas necesita herramientas para buscar archivos que coincidan con criterios específicos en el sistema de archivos. En esta sección, se analizan dos comandos que pueden buscar archivos en la jerarquía de sistemas de archivos:

El comando locate busca un índice generado previamente para nombres de archivo o rutas de archivos y arroja los resultados instantáneamente.

El comando find busca archivos en tiempo real mediante un análisis de la jerarquía de sistemas de archivos.

Localización de archivos por nombre
El comando locate busca archivos en función del nombre o la ruta al archivo. El comando es rápido porque busca esta información de la base de datos mlocate. Sin embargo, esta base de datos no se actualiza en tiempo real y requiere actualizaciones frecuentes para obtener resultados precisos. Esta función también significa que el comando locate no busca archivos creados desde la última actualización de la base de datos.

La base de datos locate se actualiza automáticamente todos los días. Sin embargo, el usuario root puede emitir el comando updatedb para forzar una actualización inmediata.

[root@host ~]# updatedb
El comando locate restringe los resultados para los usuarios sin privilegios. Para ver el nombre del archivo resultante, el usuario debe tener permiso de búsqueda en el directorio en el que reside el archivo. Por ejemplo, ubique los archivos que el usuario developer puede leer y que coinciden con la palabra clave passwd en el nombre o la ruta:

[developer@host ~]$ locate passwd
/etc/passwd
/etc/passwd-
/etc/pam.d/passwd
...output omitted...
El siguiente ejemplo muestra el nombre de archivo o la ruta para una coincidencia parcial con la consulta de búsqueda:

[root@host ~]# locate image
/etc/selinux/targeted/contexts/virtual+_+image_context
/usr/bin/grub2-mkimage
/usr/lib/sysimage
...output omitted...
El comando locate con la opción -i realiza una búsqueda que distingue entre mayúsculas y minúsculas. Esta opción devuelve todas las combinaciones posibles de letras mayúsculas y minúsculas coincidentes:

[developer@host ~]$ locate -i messages
...output omitted...
/usr/share/locale/zza/LC_MESSAGES
/usr/share/makedumpfile/eppic_scripts/ap_messages_3_10_to_4_8.c
/usr/share/vim/vim82/ftplugin/msmessages.vim
...output omitted...
El comando locate con la opción -n limita el número de resultados de búsqueda obtenidos. En el siguiente ejemplo, se limitan los resultados de búsqueda arrojados por el comando locate a las primeras cinco coincidencias:

[developer@host ~]$ locate -n 5 passwd
/etc/passwd
/etc/passwd-
/etc/pam.d/passwd
...output omitted...
Búsqueda de archivos en tiempo real
El comando find localiza los archivos mediante una búsqueda en tiempo real en la jerarquía de sistemas de archivos. Este comando es más lento pero más preciso que el comando locate. El comando find también puede buscar archivos según criterios que no sean el nombre del archivo, como los permisos del archivo, el tipo de archivo, su tamaño o la hora de su modificación.

El comando find examina los archivos en el sistema de archivos con la cuenta de usuario que ejecutó la búsqueda. El usuario que ejecuta el comando find debe tener permiso de lectura y ejecución en un directorio para examinar su contenido.

El primer argumento para el comando find es el directorio en que se realizará la búsqueda. Si el comando find omite el argumento del directorio, comienza la búsqueda en el directorio actual y busca coincidencias en los subdirectorios.

Para buscar archivos por nombre de archivo, use el comando find con la opción -name FILENAME para devolver la ruta de los archivos que coinciden exactamente con FILENAME. Por ejemplo, para buscar los archivos sshd_config en el directorio root /, ejecute el siguiente comando:

[root@host ~]# find / -name sshd_config
/etc/ssh/sshd_config
Nota
En el comando find, las opciones de palabras completas usan un solo guion para las opciones, a diferencia de un guion doble para la mayoría de los otros comandos de Linux.

Los comodines están disponibles para buscar el nombre de un archivo y arrojan todos los resultados que son coincidencias parciales. Con los comodines, es esencial poner entre comillas el nombre del archivo para evitar que el terminal interprete el comodín.

En el siguiente ejemplo, busque archivos comenzando en el directorio / que finalizan con la extensión .txt:

[root@host ~]# find / -name '*.txt'
...output omitted...
/usr/share/libgpg-error/errorref.txt
/usr/share/licenses/audit-libs/lgpl-2.1.txt
/usr/share/licenses/pam/gpl-2.0.txt
...output omitted...
Para buscar archivos en el directorio /etc/ que contienen la cadena pass, ejecute el siguiente comando:

[root@host ~]# find /etc -name '*pass*'
/etc/passwd-
/etc/passwd
/etc/security/opasswd
...output omitted...
Para realizar una búsqueda que no distinga entre mayúsculas y minúsculas de un nombre de archivo determinado, use el comando find con la opción -iname, seguida del nombre del archivo que desea buscar. Para buscar archivos con texto que no distinga entre mayúsculas y minúsculas, y que coincida con la cadena messages, en sus nombres en el directorio root /, ejecute el siguiente comando:

[root@host ~]# find / -iname '*messages*'
/sys/power/pm_debug_messages
/usr/lib/locale/C.utf8/LC_MESSAGES
/usr/lib/locale/C.utf8/LC_MESSAGES/SYS_LC_MESSAGES
...output omitted...
Búsqueda de archivos en función de la propiedad o los permisos
El comando find busca archivos en función de la propiedad o los permisos. El comando find con las opciones -user y -group busca por nombre de usuario y grupo, o por ID de usuario e ID de grupo.

Para buscar archivos en el directorio /home/developer que es propietario del usuario developer:

[developer@host ~]$ find -user developer
.
./.bash_logout
./.bash_profile
...output omitted...
Para buscar archivos en el directorio /home/developer que es propietario del grupo developer:

[developer@host ~]$ find -group developer
.
./.bash_logout
./.bash_profile
...output omitted...
Para buscar archivos en el directorio /home/developer que es propietario del ID de usuario 1000:

[developer@host ~]$ find -uid 1000
.
./.bash_logout
./.bash_profile
...output omitted...
Para buscar archivos en el directorio /home/developer que es propietario del ID del grupo 1000:

[developer@host ~]$ find -gid 1000
.
./.bash_logout
./.bash_profile
...output omitted...
El comando find con las opciones -user y -group busca archivos donde el propietario del archivo y el propietario del grupo son diferentes. En el siguiente ejemplo, se enumeran los archivos que posee el usuario root y con el grupo mail:

[root@host ~]# find / -user root -group mail
/var/spool/mail
...output omitted...
Se usa el comando find con la opción -perm para buscar archivos con una serie de permisos particulares. Los valores octales definen los permisos con 4, 2 y 1 para leer, escribir y ejecutar. Los permisos están precedidos por un signo / o - para controlar los resultados de la búsqueda.

Un permiso octal precedido por el signo / coincide con archivos que tengan al menos un permiso establecido por usuario, grupo u otro, para esa serie de permisos. Un archivo con los permisos r--r--r-- no coincide con el permiso /222 pero coincide con el permiso rw-r--r--. Un signo - antes del permiso significa que las tres partes de los permisos deben coincidir. Para el ejemplo anterior, los archivos con los permisos rw-rw-rw- coinciden. También puede usar el comando find con la opción -perm para establecer permisos simbólicamente.

Por ejemplo, los siguientes comandos coinciden con cualquier archivo del directorio /home para el cual el usuario propietario tiene permisos de lectura, escritura y ejecución, los miembros del grupo propietario tienen permisos de lectura y escritura, y los demás tienen acceso de solo lectura. Ambos comandos son equivalentes; el primero usa el método octal para los permisos, mientras que el segundo usa los métodos simbólicos.

[root@host ~]# find /home -perm 764
...output omitted...
[root@host ~]# find /home -perm u=rwx,g=rw,o=r
...output omitted...
El comando find, opción -ls, es muy conveniente cuando se buscan archivos por permisos, ya que proporciona información para los archivos, incluidos sus permisos.

[root@host ~]# find /home -perm 764 -ls
 26207447   0 -rwxrw-r--   1 user  user   0 May 10 04:29 /home/user/file1
Para buscar archivos respecto de los cuales el usuario tiene al menos permisos de escritura y ejecución, y el grupo tiene por lo menos permiso de escritura y los demás tienen por lo menos permiso de lectura, ejecute el siguiente comando:

[root@host ~]# find /home -perm -324
...output omitted...
[root@host ~]# find /home -perm -u=wx,g=w,o=r
...output omitted...
Para buscar archivos para los cuales el usuario tiene permisos de lectura, o el grupo tiene por lo menos permisos de lectura o los demás tienen por lo menos permiso de escritura, ejecute el siguiente comando:

[root@host ~]# find /home -perm /442
...output omitted...
[root@host ~]# find /home -perm /u=r,g=r,o=w
...output omitted...
Cuando se usa con los signos / o -, el valor 0 funciona como comodín porque significa cualquier permiso.

Para buscar cualquier archivo en el directorio /home/developer para el cual los demás tienen al menos acceso de lectura en la máquina host, ejecute el siguiente comando:

[developer@host ~]$ find -perm -004
...output omitted...
[developer@host ~]$ find -perm -o=r
...output omitted...
Para buscar todos los archivos en el directorio /home/developer donde otros tienen permiso de escritura, ejecute el siguiente comando:

[developer@host ~]$ find -perm -002
...output omitted...
[developer@host ~]$ find -perm -o=w
...output omitted...
Buscar archivos según el tamaño
El comando find con la opción -size puede buscar archivos que coincidan con un valor numérico, y la unidad buscar archivos que coincidan con un tamaño especificado. Use la siguiente lista para las unidades con el comando find y la opción -size:

Para kilobytes, use la unidad k con k siempre en minúscula.

Para megabytes, use la unidad M con M siempre en mayúscula.

Para gigabytes, use la unidad G con G siempre en mayúscula.

Puede usar los caracteres más + y menos - para incluir archivos que sean más grandes y más pequeños que el tamaño dado, respectivamente. En el siguiente ejemplo se muestra una búsqueda de archivos con un tamaño exacto de 10 megabytes:

[developer@host ~]$ find -size 10M
...output omitted...
Para buscar archivos con un tamaño mayor de 10 gigabytes:

[developer@host ~]$ find -size +10G
...output omitted...
Para buscar archivos con un tamaño menor de 10 kilobytes:

[developer@host ~]$ find -size -10k
...output omitted...
Importante
El comando find con la opción -size redondea todo a unidades individuales. Por ejemplo, el comando find -size 1M muestra archivos de un tamaño menor de 1 MB porque redondea para arriba todos los archivos a 1 MB.

Búsqueda de archivos en función de la hora de modificación
El comando find con la opción -mmin, seguida de la hora en minutos, busca todos los archivos de los cuales se ha cambiado su contenido hace n minutos en el pasado. La marca de tiempo del archivo se redondea hacia abajo y admite valores fraccionarios con el rango +n y -n.

Para buscar todos los archivos con contenido modificado hace 120 minutos:

[root@host ~]# find / -mmin 120
...output omitted...
El modificador + delante de los minutos busca todos los archivos en el directorio / que cambiaron hace más de n minutos. Para buscar todos los archivos con contenido modificado hace más de 200 minutos:

[root@host ~]# find / -mmin +200
...output omitted...
El modificador - busca todos los archivos en el directorio / que cambiaron hace menos de n minutos. En el siguiente ejemplo se enumeran los archivos que cambiaron hace menos de 150 minutos:

[root@host ~]# find / -mmin -150
...output omitted...
Búsqueda de archivos en función del tipo de archivo
El comando find con la opción -type limita el alcance de la búsqueda a un tipo de archivo dado: Use los siguientes indicadores para limitar el alcance de la búsqueda:

Para archivos regulares, use el indicador f.

Para los directorios, use el indicador d.

Para enlaces blandos, use el indicador l.

Para dispositivos de bloque, use el indicador b.

Busque en todos los directorios en el directorio /etc:

[root@host ~]# find /etc -type d
/etc
/etc/tmpfiles.d
/etc/systemd
/etc/systemd/system
/etc/systemd/system/getty.target.wants
...output omitted...
Busque en todos los enlaces blandos en el directorio /:

[root@host ~]# find / -type l
...output omitted...
Busque en todos los dispositivos de bloque en el directorio /dev:

[root@host ~]# find /dev -type b
/dev/vda1
/dev/vda
El comando find con la opción -links seguida de un número busca todos los archivos que tienen un determinado conteo de enlaces duros. El número precedido por un modificador + busca archivos con un conteo más alto que el conteo de enlaces duros dado. Si el número precede a un modificador -, la búsqueda se limita a todos los archivos con un conteo de enlaces duros que sea menor que el número dado.

Busque todos los archivos regulares con más de un enlace duro:

[root@host ~]# find / -type f -links +1
...output omitted...