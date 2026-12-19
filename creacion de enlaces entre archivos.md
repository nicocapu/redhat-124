enlaces: los enlaces es cuando creas varios nombres que apuntan al mismo archivo, existen 2 tipos enlace duro y enlace simbolico

crear enlaces duros: 

cada archivos comienza con un solo enlace duro, para que te hagas una idea despues de que se crea el enlace no se lodra distinguir la diferencia entre el enlace que se creo y el nombre orignal del archivo

ls -l: para determinar si un archivo tiene varios enlaces duros

ejemplo:

[user@host ~]$ pwd
/home/user
[user@host ~]$ ls -l newfile.txt
-rw-r--r--. 1 user user 0 Mar 11 19:19 newfile.txt

ln: se utiliza este comando para crear el enlcace duro que apunta a un archivo existente

ejemplo:

[user@host ~]$ ln newfile.txt /tmp/newfile-hlink2.txt
[user@host ~]$ ls -l  newfile.txt /tmp/newfile-hlink2.txt
-rw-rw-r--. 2 user user 12 Mar 11 19:19 newfile.txt
-rw-rw-r--. 2 user user 12 Mar 11 19:19 /tmp/newfile-hlink2.txt

ls -i: se utiliza cuando queremos determinar si 2 archivos tienen un enlace duro enumerando el inodo de cada archivo, si los archivos estan en el mismo sistema de archivos y sus inodos son los mismos los archivos son enlaces duros

ejemplo:

[user@host ~]$ ls -il newfile.txt /tmp/newfile-hlink2.txt
8924107 -rw-rw-r--. 2 user user 12 Mar 11 19:19 newfile.txt
8924107 -rw-rw-r--. 2 user user 12 Mar 11 19:19 /tmp/newfile-hlink2.txt

se podra acceder al contenido del archivo incluso si el archivo original es eliminado siempre y cuando se mantenga al menos un enlace duro


Limitaciones de los enlaces duros:

1. en primer lugar los enlaces duros solo se pueden utilizar con archivos normales, no se puede usar ln para crear un enlace a un directoro o a un archivo especial
2. solo se pueden usar enlaces duros si ambos archivos estan en el mismo sistema de archivos

df: se utiliza para enumerar los directorios que estan en diferentes sistemas de archivos

ejemplo:

[user@host ~]$ df
Filesystem                   1K-blocks    Used Available Use% Mounted on
devtmpfs                        886788       0    886788   0% /dev
tmpfs                           902108       0    902108   0% /dev/shm
tmpfs                           902108    8696    893412   1% /run
tmpfs                           902108       0    902108   0% /sys/fs/cgroup
/dev/mapper/rhel_rhel9--root  10258432 1630460   8627972  16% /
/dev/sda1                      1038336  167128    871208  17% /boot
tmpfs                           180420       0    180420   0% /run/user/1000

los archivos que estan en 2 directorios duiferentes con el indicador "mounted on"  y sus subdirectorios estan en sistemas de archivos distintos

por lo tanto en el sistema del ejemplo anterior se puede crear un enlace duro entre los archivos /var/tmp/link1 y /home/user/file porque ambos son subdirectorios del directorio /  sin embargo no puede crear un enlace duro entre los archivos /var/tmp/link1 y /home/user/file ya que el primer archivo esta en un subdirectorio del /boot y esta en el sistema de archivos dev/sda1 y el segundo archivo esta en el sistema de archivos /dev/mapper/rhel_rhel9—​root.

crear enlaces simbolicos:

ln -s se utiliza para crear un enlace simbolico tambien conocido como enlace blando, este tipo de enlaces no son archivos normales, son archivos especiales o directorios exitentes

ventajas:
1. se pueden vincular a 2 archivos en diferentes sistemas de archivos
2. pueden apuntar a un directorio o archivo especial


ejemplo:

[user@host ~]$ ln -s /home/user/newfile-link2.txt /tmp/newfile-symlink.txt
[user@host ~]$ ls -l newfile-link2.txt /tmp/newfile-symlink.txt
-rw-rw-r--. 1 user user 12 Mar 11 19:19 newfile-link2.txt
lrwxrwxrwx. 1 user user 11 Mar 11 20:59 /tmp/newfile-symlink.txt -> /home/user/newfile-link2.txt
[user@host ~]$ cat /tmp/newfile-symlink.txt
Symbolic Hello World

en el ejempo que acabamos de ver el primer caracter de la lista larga para el archivo:

 /tmp/newfile-symlink.txt es l (letra I)

cuando se elimina el archivo regular original el enlace simbolico seguira apuntando al archivo pero el destino desaparece a esto se le denomina "enlace simbolico colgante"

ejemplo:

[user@host ~]$ rm -f newfile-link2.txt
[user@host ~]$ ls -l /tmp/newfile-symlink.txt
lrwxrwxrwx. 1 user user 11 Mar 11 20:59 /tmp/newfile-symlink.txt -> /home/user/newfile-link2.txt
[user@host ~]$ cat /tmp/newfile-symlink.txt
cat: /tmp/newfile-symlink.txt: No such file or directory


IMPORTANTE: Un efecto adicional del enlace simbolico colgante en el ejemplo anterior es que si usted crea un archivo con el mismo nombre que el archivo eliminado (/home/user/newfile-link2.txt), el enlace simbolico ya no estara "colgando" y apuntara al archivo nuevo. Los enlaces duros no funcionan de esta forma. Si borra un enlace duro y luego usa herramientas normales (en lugar de ln) para crear un archivo con el mismo nombre, el nuevo archivo no se vincula al archivo anterior. Considere la siguiente manera de comparar enlaces duros y enlaces simbolicos para comprender como funcionan:

Un enlace duro apunta un nombre a los datos de un dispositivo de almacenamiento.

Un enlace simbolico apunta un nombre a otro nombre, que apunta a datos en un dispositivo de almacenamiento.

el enlace simbolico funciona como un directorio si usa cd para cambiar al enlace simbolico este lo redirije al directorio enlazado, si desea actualizar el directorio de trabajo actual con el nombre del directorio real puede usar la opcion -p

ejemplo:

[user@host ~]$ ln -s /etc /home/user/configfiles
[user@host ~]$ cd /home/user/configfiles
[user@host configfiles]$ pwd
/home/user/configfiles
[user@host configfiles]$ cd -P /home/user/configfiles
[user@host etc]$ pwd
/etc
