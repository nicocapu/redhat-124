id: se utiliza para mostrar informacion acerca del usuario con sesion iniciada actualmente

ejemplo:
[user01@host ~]$ id
uid=1000(user01) gid=1000(user01) groups=1000(user01) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

si se le agraga como argumento un usuario especifico se puede ver informacion basica sobre otro usuario

ejemplo:
[user01@host ~]$ id user02
uid=1002(user02) gid=1001(user02) groups=1001(user02) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

ls -l: se utiliza para ver el propietario de un archivo
ls -ld: se utiliza para ver el propietario de un directorio

ejemplo:
[user01@host ~]$ ls -l mytextfile.txt
-rw-rw-r--. 1 user01 user01 0 Feb  5 11:10 mytextfile.txt
[user01@host]$ ls -ld Documents
drwxrwxr-x. 2 user01 user01 6 Feb  5 11:10 Documents

ps: se utiliza para ver la informacion del proceso
ps -a: se utiliza para ver todos los procesos con una terminal
ps -u: se utiliza para ver al usuario asociado con un proceso
ejemplo:
[user01@host ~]$ ps -au
USER     PID %CPU %MEM    VSZ   RSS TTY    STAT START  TIME COMMAND
root    1690  0.0  0.0 220984  1052 ttyS0  Ss+  22:43  0:00 /sbin/agetty -o -p -- \u --keep-baud 1
user01  1769  0.0  0.1 377700  6844 tty2   Ssl+ 22:45  0:00 /usr/libexec/gdm-x-session --register-
user01  1773  1.3  1.3 528948 78356 tty2   Sl+  22:45  0:03 /usr/libexec/Xorg vt2 -displayfd 3 -au
user01  1800  0.0  0.3 521412 19824 tty2   Sl+  22:45  0:00 /usr/libexec/gnome-session-binary
user01  3072  0.0  0.0 224152  5756 pts/1  Ss   22:48  0:00 -bash
user01  3122  0.0  0.0 225556  3652 pts/1  R+   22:49  0:00 ps -au

la informacion de los usuarios se guarda en /etc/passwd

ejemplo: 
[user01@host ~]$ cat /etc/passwd
...output omitted...
user01:x:1000:1000:User One:/home/user01:/bin/bash

* user01: nombre del usuario para este usuario
* x: la password cifrada del usuario
* 1000: el numero UID para esta cuenta del usuario
* 1000: el numero de GID para el grupo principal de esta cuenta de usuario
* user one: un breve comentario
* /home/user01: el directorio de inicio del usuario y el directorio de trabajo inicial cuando se inicia la shell
* /bin/bash o /sbin/nologin: el programa de shell predeterminado para este usuario

la informcion de los grupos se guarda en /etc/group
ejemplo:
[user01@host ~]$ cat /etc/group
...output omitted...
group01:x:10000:user01,user02,user03

* group01: nombre para este grupo
* x: campo de contraseña de grupo
* 1000: el numero GID para este grupo
* user01,user02,user03: una lista de usuarios que son miembros de este grupo