rutas absolutas y relativas:
la ruta de un archivo o directorio especifica su direccion unica en el sistema de archivos

rutas absolutas: una ruta absoluta es un nombre completamente calificado que especifica la ubicacion exacta del archivo en la jerarquia del sistema de archivos.
la ruta absoluta empieza en el subdirectorio root(/) e ioncluye cada subdirectorio que se debe atravesar para llegar al archivo especifico

ejemplo: /var/log/messages

el directorio de trabajo actual y las rutas relativas:

cuando un usuario inicia sesion y abre una ventana de comandos, la ubicacion inicial normalmente es el directorio de inicio del usuario. los procesos del sistema tambien tienen un directorio inicial. los usuarios y los procesos cambian de dierectorio segun sea necesario.

al igual que una ruta absoluta la ruta relativa identifica una ubicacion unica y especifica solo la ruta necesaria para llegar a la ubicacion desde el directorio de trabajo

los nombres de rutas relativas siguen una regla simple: un nombre de ruta que no tenga otro caracter mas que una barra inclinada(/) es un nombre de ruta relativa 

por ejemplo: en relacion con el directorio /var el achivo de registro de mensajes es log/messages

los sistemas de archivos de linux incluidos: ext4, XFS, GFS2 y GlusterFS. distinguen entre mayusculas y minusculas si se crean los archivos FileCase.txt y filecase.txt en el mismo directorio se obtienen 2 archivos exclusivos

los sistemas de archivos que no pertenecen a linux podrian actuar de forma diferente por ejemplo VFAT, NTFS de microsoft y HFS+ de apple que no distinguen entre mayusculas y minusculas

navegar por rutas en el sistem de archivos:

pwd: el comando pwd muestra el nombre completo de ruta del directorio de trabajo actual para esa shell este comando puede ayudarlo a determinar la sintaxis para acceder a los archivos por medio de nombres de ruta relativa

ls: el comando ls enumera el contenido del directorio para el directorio especificado, si no se especifica un directorio se enumera el contenido del directorio actual

ejemplo:

[user@host ~]$ pwd
/home/user
[user@host ~]$ ls
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos
[user@host ~]$

cd: se usa para cambiar la direccion actual de la shell, si no se especifica ningun argumento cambia a su directorio de inicio

ejemplo:

[user@host ~]$ pwd
/home/user
[user@host ~]$ cd Videos
[user@host Videos]$ pwd
/home/user/Videos
[user@host Videos]$ cd /home/user/Documents
[user@host Documents]$ pwd
/home/user/Documents
[user@host Documents]$ cd
[user@host ~]$ pwd
/home/user
[user@host ~]$

touch: actualiza la marca de tiempo del archivo con respecto a la fecha y hora actual sin modificarlo, este comando se usa para crear archivos vacios ya que si se utiliza el comando touch con un nombre de archivo que no existe se crea este nuevo archivo

ejemplo:

[user@host ~]$ touch Videos/blockbuster1.ogg
[user@host ~]$ touch Videos/blockbuster2.ogg
[user@host ~]$ touch Documents/thesis_chapter1.txt
[user@host ~]$ touch Documents/thesis_chapter2.txt
[user@host ~]$

ls(2): el comando ls tiene varias opciones para mostrar atributos en los archivos, las opciones mas utilizadas son: -l(formato de enumeracion extensa)
-a(todos los archivos incluidos los archivos ocultos)
-R(recurrente para incluir el contenido de todos los subdirectorios)

ejemplo: 

[user@host ~]$ ls -l
total 0
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Desktop
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Documents
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Downloads
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Music
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Pictures
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Public
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Templates
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Videos
[user@host ~]$ ls -la
total 40
drwx------. 17 user user 4096 Mar  2 03:07 .
drwxr-xr-x.  4 root root   35 Feb 10 10:48 ..
drwxr-xr-x.  4 user user   27 Mar  2 03:01 .ansible
-rw-------.  1 user user  444 Mar  2 04:32 .bash_history
-rw-r--r--.  1 user user   18 Aug  9  2021 .bash_logout
-rw-r--r--.  1 user user  141 Aug  9  2021 .bash_profile
-rw-r--r--.  1 user user  492 Aug  9  2021 .bashrc
drwxr-xr-x.  9 user user 4096 Mar  2 02:45 .cache
drwxr-xr-x.  9 user user 4096 Mar  2 04:32 .config
drwxr-xr-x.  2 user user    6 Mar  2 02:45 Desktop
drwxr-xr-x.  2 user user    6 Mar  2 02:45 Documents
...output omitted...

en la parte superior de la lista hay 2 directorios especiales, un punto(.) se refiere al directorio actual, 2 puntos(..), se refiere al directorio principal. estos directorios son utiles cuando se usan comandos de gestion de archivos

importante: los nombres de archivos que comienzan con "." indican archivos ocultos, no se los puede ver en la vista normal con ls y otros comandos, los archivos ocultos evitan que los archivos de configuracion necesarios del usuario llenen los directorios de inicio. Existen muchos comandos que procesan archivos ocultos solo con opciones de linea de comandos especificas y previenen que la configuracion de un usuario se copie por accidente en otros directorios o usuarios.

~: tambien se puede usar el caracter especial tilde(~) en combinacion con otros comandos para una mejor interaccion con el directorio de inicio

ejemplo:

[user@host ~]$ cd /var/log/
[user@host log]$ ls -l ~
total 0
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Desktop
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Documents
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Downloads
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Music
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Pictures
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Public
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Templates
drwxr-xr-x. 2 user user 6 Mar  2 02:45 Videos
[user@host ~]$

cd(2): el comando cd tiene muchas opciones, algunas de estas son utiles para practicar temprano y usar con frecuencia
    cd -: cambia al directorio anterior. en el siguiente ejemplo se ilustra este comportamiento y se alterna entre 2 directorios lo cual es util para procesar una serie de tareas similares

ejemplo: 

[user@host ~]$ cd Videos
[user@host Videos]$ pwd
/home/user/Videos
[user@host Videos]$ cd /home/user/Documents
[user@host Documents]$ pwd
/home/user/Documents
[user@host Documents]$ cd -
[user@host Videos]$ pwd
/home/user/Videos
[user@host Videos]$ cd -
[user@host Documents]$ pwd
/home/user/Documents
[user@host Documents]$ cd -
[user@host Videos]$ pwd
/home/user/Videos
[user@host Videos]$ cd
[user@host ~]$

    cd ..: este comando usa el directorio oculto(..) para ascender un nivel hasta el directorio principal sin necesidad de saberse el nombre de este

ejemplo: 

[user@host Videos]$ pwd
/home/user/Videos
[user@host Videos]$ cd .
[user@host Videos]$ pwd
/home/user/Videos
[user@host Videos]$ cd ..
[user@host ~]$ pwd
/home/user
[user@host ~]$ cd ..
[user@host home]$ pwd
/home
[user@host home]$ cd ..
[user@host /]$ pwd
/
[user@host /]$ cd
[user@host ~]$ pwd
/home/user
[user@host ~]$
