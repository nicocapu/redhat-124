# realizacion de trabajos en segundo plano
Cualquier comando o tuberia puede iniciarse en segundo plano si se anexa el signo ampersand (&) al comando. La shell Bash muestra un numero de trabajo (exclusivo de la sesion) y el identificador de proceso del proceso adicional nuevo. La shell no espera que finalice el proceso adicional, sino que muestra el prompt de shell.

[user@host ~]$ sleep 10000 &
[1] 5947
[user@host ~]$

Cuando una linea de comandos que contiene una tuberia (|) se envia a un segundo plano, se muestra el PID del ultimo comando de la tuberia. Todos los procesos de la tuberia son miembros de ese trabajo.

[user@host ~]$ example_command | sort | mail -s "Sort output" &
[1] 5998

Use el comando jobs para mostrar la lista de trabajos para la sesion de la shell.

[user@host ~]$ jobs
[1]+ Running    sleep 10000 &
[user@host ~]$

Use el comando fg para traer un trabajo en segundo plano al primer plano. Use el formato (%jobNumber) para especificar el proceso en primer plano.

[user@host ~]$ fg %1
sleep 10000

Para enviar un proceso en primer plano a segundo plano, presione primero la solicitud de suspension (Ctrl+z) en el terminal. El trabajo se colocara en segundo plano y se suspendera.

[user@host ~]$ sleep 10000
^Z
[1]+  Stopped                 sleep 10000
[user@host ~]$

El comando ps j muestra informacion relacionada con los trabajos. Use el comando ps j para buscar procesos e informacion de la sesion.

* La PID es la unica ID de proceso del proceso.

* La PPID es el PID del proceso principal de este proceso, el proceso que lo comenzo (bifurco).

* La PGID es el identificador de proceso del lider del grupo de procesos, generalmente el primer proceso en la tuberia del trabajo.

* La SID es el identificador de proceso del lider de sesion, que (para un trabajo) es generalmente la shell interactiva que se esta ejecutando en su terminal de control.

ejemplo:

[user@host ~]$ ps j
 PPID   PID  PGID   SID TTY      TPGID STAT   UID   TIME COMMAND
 2764  2768  2768  2768 pts/0     6377 Ss    1000   0:00 /bin/bash
 2768  5947  5947  2768 pts/0     6377 T     1000   0:00 sleep 10000
 2768  6377  6377  2768 pts/0     6377 R+    1000   0:00 ps j

Use el comando bg con el ID de trabajo para comenzar a ejecutar el proceso suspendido.

[user@host ~]$ bg %1
[1]+ sleep 10000 &

La shell emite una advertencia al usuario que intente salir de una ventana de terminal (sesion) con trabajos suspendidos. Si el usuario vuelve a intentar salir de inmediato, los trabajos suspendidos se anulan.