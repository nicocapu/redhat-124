Comandos:
whoami: te imprime el nombre de usuario
date: muestra la fecha y hora actuales, el superusuario tambien puede usar este comando para configurar el reloj del sistema, un argumento que comienza con el signo mas (+) especifica una cadena de formato para el comando date
ej:
[user@host ~]$ date
Sun Feb 27 08:32:42 PM EST 2022
[user@host ~]$ date +%R
20:33
[user@host ~]$ date +%x
02/27/2022

passwd: este comando sin opciones cambia la password del usuario actual, primero se debe colocar la password actual para despues colocar la nueva password y repetirla para evitar el error humano, el superusuario puede cambiar la password de otros usuarios
ejemplo: 
[user@host ~]$ passwd
Changing password for user user.
Current password: old_password
New password: new_password
Retype new password: new_password
passwd: all authentication tokens updated successfully.

file: linux no requiere extensiones de nombre de archivo para clasificar los archivos por tipo, este comando escanea el encabezado compilado de un archivo en busca de un magic number de 2 digitos y muestra su tipo, los archivos de texto se reconocen porque no estan compilados
ejemplo:
[user@host ~]$ file /etc/passwd
/etc/passwd: ASCII text
[user@host ~]$ file /bin/passwd
/bin/passwd: setuid ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=a467cb9c8fa7306d41b96a820b0178f3a9c66055, for GNU/Linux 3.2.0, stripped
[user@host ~]$ file /home
/home: directory

cat: este comando se usa a menudo en linux, con este se pueden crear archivos individuales o multiples, ver el contenido de archivos, concatenar el contenido de diversos archivos y redirigirlo a un terminal o archivos
ejemplo(ver contenido del archivo):
[user@host ~]$ cat /etc/passwd
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
...output omitted...

ejemplo(mostrar el contenido de varios archivos):
[user@host ~]$ cat file1 file2
Hello World!!
Introduction to Linux commands.

algunos archivos son largos y necesitan mas espacio del que proporciona el terminal

less: avanzar y retroceder por paginas de los archivos y le permite al usuario desplazarse a su gusto

comandos head y tail: muestran muestran el comienzo y el final del archivo respectivamente con la opcion -n puedes especificar la cantidad de lineas que quieres ver

ejemplos:
[user@host ~]$ head /etc/passwd
root:x:0:0:root:/root:/bin/bash
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
adm:x:3:4:adm:/var/adm:/sbin/nologin
lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
sync:x:5:0:sync:/sbin:/bin/sync
shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown
halt:x:7:0:halt:/sbin:/sbin/halt
mail:x:8:12:mail:/var/spool/mail:/sbin/nologin
operator:x:11:0:operator:/root:/sbin/nologin
[user@host ~]$ tail -n 3 /etc/passwd
gdm:x:42:42::/var/lib/gdm:/sbin/nologin
gnome-initial-setup:x:980:978::/run/gnome-initial-setup/:/sbin/nologin
dnsmasq:x:979:977:Dnsmasq DHCP and DNS server:/var/lib/dnsmasq:/sbin/nologin

wc: el comando wc cuenta lineas, palabras y caracteres en un archivo. use las opciones -l, -c o -w para mostrar solo la cantidad de lineas,caracteres o palabras respectivamente

ejemplos: [user@host ~]$ wc /etc/passwd
41   98 2338 /etc/passwd
[user@host ~]$ wc -l /etc/passwd ; wc -l /etc/group
41 /etc/passwd
63 /etc/group
[user@host ~]$ wc -c /etc/group /etc/hosts
883 /etc/group
114 /etc/hosts
997 total

useradd: este comando tiene muchas opciones dificiles de recordar por lo que se suele utilizar doble tab para tener una lista de todas sus opciones

ejemplo:
[root@host ~]# useradd --Tab+Tab 1
--badnames              --gid                   --no-log-init           --shell
--base-dir              --groups                --non-unique            --skel
--btrfs-subvolume-home  --help                  --no-user-group         --system
--comment               --home-dir              --password              --uid
--create-home           --inactive              --prefix                --user-group
--defaults              --key                   --root
--expiredate            --no-create-home        --selinux-user


Notas:
para escribir mas de un comando en una sola linea use punto y coma(;) como separador de comando
ejemplo:
[user@host ~]$ command1 ; command2
command1 output
command2 output
[user@host ~]$

autocompletado tab: el autocompletado con tab permite que el usuario complete comando rapidamente, si los caracteres escritos no son unicos se mostrara una lista con todos los comandos que comienzan con los caracteres ya escritos
ejemplo: 
[user@host ~]$ pasTab+Tab1
passwd       paste        pasuspender
[user@host ~]$ passTab 2
[user@host ~]$ passwd
Changing password for user user.
Current password:

el autocompletado tab tambien puede usarse para completar nombres de archivos, si se presiona una vez se autocompleta el nombre del archivo tanto como sea posible si se presiona la tecla tab por segunda vez shell mostrara todos los archivos que coinciden con el patron actual
ejemplo:
[user@host ~]$ ls /etc/pasTab 1
[user@host ~]$ ls /etc/passwdTab 2
passwd   passwd-

escribir un comando largo en varias lineas: la ventana de comnados muy largos los delimita cuando el cursor llega al margen derecho, para escribir el comando en mas de una linea se utiliza la barra invertida (\) conocido como caracter de escape, este caracter ignora la funcion de enter que complet el comando y solo lo vuelve un salto de linea

ejemplo:

[user@host ~]$ head -n 3 \
/usr/share/dict/words \
/usr/share/dict/linux.words
==> /usr/share/dict/words <==
1080
10-point
10th

==> /usr/share/dict/linux.words <==
1080
10-point
10th


mostrar el historial de comandos:
    history: muestra una lista de los comandos ejecutados anteriormente con un numero de comando como prefijo
 el caracter(!) sirve para expandir los comandos anteriores sin volver a escribirlos
 este caracter se puede combinar con el un numero para expandir la lista hasta que el comando coincida con el numero especificado
 tambien se puede combinar con string para que la lista se expanda hasta que el comando comience con la cadena especificada
 ejemplo:
 [user@host ~]$ history
...output omitted...
   23  clear
   24  who
   25  pwd
   26  ls /etc
   27  uptime
   28  ls -l
   29  date
   30  history
[user@host ~]$ !ls
ls -l
total 0
drwxr-xr-x. 2 student student 6 Feb 27 19:24 Desktop
...output omitted...
[user@host ~]$ !26
ls /etc
abrt                     hosts                     pulse
adjtime                  hosts.allow               purple
aliases                  hosts.deny                qemu-ga
...output omitted...

tambien se pueden usar las flechas del teclado para navegar por el historial


tabla de metodos abreviados

ctrl+A: ir al inicio de la linea de comandos
ctrl+E: ir al final de la linea de comandos
ctrl+U: borrar desde el cursor hasta el inicio de la linea de comandos
ctrl+K: borrar desde el inicio hasta el final de la linea de comandos
ctrl + <-: ir al inicio de la palabra anterior en la linea de comandos
ctrl + ->: ir al inicio de la palabra siguiente en la linea de comandos

ctrl+R: buscar un patron en la lista de historial de comandos

