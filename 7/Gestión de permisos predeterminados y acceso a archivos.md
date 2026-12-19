# permisos especiales

Permiso/	Efecto en los archivos/	Efecto en los directorios
u+s (suid)/	El archivo se ejecuta con el usuario propietario del archivo, no con el usuario que lo ejecuto./	No hay efectos.
g+s (sgid)/	El archivo se ejecuta como el grupo propietario./	Los archivos creados en el directorio han establecido al propietario del grupo para que coincida con el propietario del grupo del directorio.
o+t (sticky)/	No hay efectos./	Los usuarios con acceso de escritura al directorio no pueden eliminar ni cambiar el nombre de los archivos que no son de su propiedad.

ejemplo setuid:
[user@host ~]$ ls -l /usr/bin/passwd
-rwsr-xr-x. 1 root root 35504 Jul 16  2010 /usr/bin/passwd

ejemplo setgid:
[user@host ~]$ ls -ld /run/log/journal
drwxr-sr-x. 3 root systemd-journal 60 May 18 09:15 /run/log/journal

ejemplo sticky bit:
[user@host ~]$ ls -ld /tmp
drwxrwxrwt. 39 root root 4096 Feb  8 20:52 /tmp

# establecer permisos especiales

* Simbolico: setuid = u+s; setgid = g+s; sticky = o+t
* Octal: En el cuarto digito anterior añadido; setuid = 4; setgid = 2; sticky = 1

ejemplos de permisos especiales:

Agregue el bit setgid en el directorio example mediante el uso del metodo simbolico:
[user@host ~]# chmod g+s example

Elimine el bit sticky del directorio example mediante el metodo simbolico:
[user@host ~]# chmod o-t example

Establezca el bit setgid y agregue permisos de lectura/escritura/ejecucion para el usuario y grupo, sin acceso para otros, en el directorio example con el metodo octal:
[user@host ~]# chmod 2770 example

# Permisos predeterminados de archivos

umask=0022

ejemplo:

[user@host ~]$ umask
0022
[user@host ~]$ mkdir default
[user@host ~]$ ls -ld default
drwxr-xr-x. 2 user user 0 May  9 01:54 default

Al establecer el valor de umask en 0, los permisos del archivo para otros cambian de lectura a lectura y escritura. Los permisos del directorio para otros cambian de lectura y ejecución a lectura, escritura y ejecución.

[user@host ~]$ umask 0
[user@host ~]$ touch zero.txt
[user@host ~]$ ls -l zero.txt
-rw-rw-rw-. 1 user user 0 May  9 01:54 zero.txt
[user@host ~]$ mkdir zero
[user@host ~]$ ls -ld zero
drwxrwxrwx. 2 user user 0 May  9 01:54 zero

Para enmascarar todos los permisos de archivos y directorios para otros, establezca el valor de umask en 007.

[user@host ~]$ umask 007
[user@host ~]$ touch seven.txt
[user@host ~]$ ls -l seven.txt
-rw-rw----. 1 user user 0 May  9 01:55 seven.txt
[user@host ~]$ mkdir seven
[user@host ~]$ ls -ld seven
drwxrwx---. 2 user user 0 May  9 01:54 seven

Un umask de 027 garantiza que los nuevos archivos tengan permisos de lectura y escritura para el usuario y permisos de lectura para el grupo. Los nuevos directorios tienen permiso de lectura y ejecución para el grupo y no tienen permisos para otros.

[user@host ~]$ umask 027
[user@host ~]$ touch two-seven.txt
[user@host ~]$ ls -l two-seven.txt
-rw-r-----. 1 user user 0 May  9 01:55 two-seven.txt
[user@host ~]$ mkdir two-seven
[user@host ~]$ ls -ld two-seven
drwxr-x---. 2 user user 0 May  9 01:54 two-seven

El usuario root puede cambiar la umask predeterminada para las shells sin inicio de sesión interactivas agregando el script de inicio de shell local-umask.sh en el directorio /etc/profile.d/. En el siguiente ejemplo, se muestra el archivo local-umask.sh:

[root@host ~]# cat /etc/profile.d/local-umask.sh
# Overrides default umask configuration asda sda
if [ $UID -gt 199 ] && [ "`id -gn`" = "`id -un`" ]; then
    umask 007
else
    umask 022
fi