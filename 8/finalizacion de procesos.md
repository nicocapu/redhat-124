# control de procesos con señales

Una señal es la interrupcion de software que se envia a un proceso. Indica eventos de informe a un programa que esta en ejecucion. Los eventos que generan una señal pueden ser un error, evento externo (una solicitud de entrada o salida o un temporizador vencido), o el uso explicito de un comando emisor de señal o secuencia de teclado.

En la siguiente tabla, se enumeran las señales fundamentales usadas por los administradores del sistema para la administracion de procesos de rutina. Puede referirse a las señales ya sea por su nombre abreviado (HUP) o nombre propio (SIGHUP).

# señales fundamentales de gestion de procesos

Señal /	Nombre /	Definicion
1    /	HUP    /	Hangup : Se usa para informar la finalizacion del proceso de control  de    un terminal. Ademas, solicita que se reinicie el proceso (volver a cargar la        configuracion) sin finalizacion.

2   /	INT    /	Keyboard interrupt : Provoca la finalizacion del programa. Puede bloquearse o manipularse. Enviado al presionar la secuencia de teclas INTR (Interrumpir) (Ctrl+c).

3  /	QUIT  /	Keyboard quit : Es similar a SIGINT, pero añade el volcado de un proceso en la finalizacion. Se envia cuando se presiona la secuencia de teclas QUIT (Ctrl+\).
9  /FINALIZAR/	Kill, unblockable : Provoca la finalizacion abrupta del programa. No se puede bloquear, ignorar ni manipular; sistematicamente es grave.

15 default/TERM/	Terminate : Provoca la finalizacion del programa. A diferencia de SIGKILL, puede bloquearse, ignorarse o manipularse. La forma "limpia" de solicitar la finalizacion de un programa; permite que el programa complete las operaciones esenciales y la autolimpieza antes de la finalizacion.

18       /	CONT/	Continue : Se envia a un proceso para que se reinicie, en caso de que este detenido. No puede bloquearse. Aun si se manipula, reinicia siempre el proceso.

19      /	STOP/	Stop, unblockable : Suspende el proceso. No puede bloquearse o manipularse.

20     /	TSTP/	Keyboard stop : A diferencia de SIGSTOP, puede bloquearse, ignorarse o manipularse. Enviado al presionar una secuencia de teclas de suspension (Ctrl+z).

Nota:
Los numeros de señal varian en las distintas plataformas de hardware de Linux, pero los nombres y los significados estan estandarizados. Se recomienda usar nombres de señales en lugar de numeros al realizar la señalizacion. Los numeros analizados en esta seccion son para los sistemas con arquitectura x86_64.

Cada señal tiene una accion predeterminada que, por lo general, es una de las siguientes:

* Term : finalizar un programa (se cierra) inmediatamente.

* Core : provoca que un programa guarde una imagen de la memoria (volcado central) y que, a continuacion, finalice.

* Stop : provoca que un programa deje de ejecutarse (se suspenda) y espere para continuar (se reinicie).

Los programas reaccionan ante señales de eventos esperadas mediante la implementacion de rutinas de controlador que ignoren, reemplacen o amplien la accion predeterminada de una señal.

# Envio de señales mediante una solicitud explicita

Puede indicar el proceso en primer plano actual mediante la escritura de una secuencia de control de teclado para suspender (Ctrl+z), finalizar (Ctrl+c) o realizar un volcado central (Ctrl+\) del proceso. Sin embargo, usara comandos emisores de señales para enviar señales a un proceso en segundo plano de una sesion diferente.

Puede especificar las señales por nombre (por ejemplo, con las opciones -HUP o -SIGHUP) o por numero (con la opcion -1 relacionada). Los usuarios pueden finalizar sus procesos, pero se necesitan privilegios de root para finalizar procesos que son propiedad de otros usuarios.

El comando kill usa un numero PID para enviar una señal a un proceso. A pesar de su nombre, el comando kill puede usarse para enviar cualquier señal y no solo aquellas para finalizar programas. Puede usar el comando kill con la opcion -l para enumerar los nombres y numeros de todas las señales disponibles.

Ejemplo:

[user@host ~]$ kill -l
 1) SIGHUP      2) SIGINT      3) SIGQUIT     4) SIGILL      5) SIGTRAP
 6) SIGABRT     7) SIGBUS      8) SIGFPE      9) SIGKILL    10) SIGUSR1
11) SIGSEGV    12) SIGUSR2    13) SIGPIPE    14) SIGALRM    15) SIGTERM
16) SIGSTKFLT  17) SIGCHLD    18) SIGCONT    19) SIGSTOP    20) SIGTSTP
...output omitted...
[user@host ~]$ ps aux | grep job
5194 0.0 0.1 222448 2980 pts/1 S  16:39 0:00 /bin/bash /home/user/bin/control job1
5199 0.0 0.1 222448 3132 pts/1 S  16:39 0:00 /bin/bash /home/user/bin/control job2
5205 0.0 0.1 222448 3124 pts/1 S  16:39 0:00 /bin/bash /home/user/bin/control job3
5430 0.0 0.0 221860 1096 pts/1 S+ 16:41 0:00 grep --color=auto job
[user@host ~]$ kill 5194
[user@host ~]$ ps aux | grep job
user   5199  0.0  0.1 222448  3132 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job2
user   5205  0.0  0.1 222448  3124 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job3
user   5783  0.0  0.0 221860   964 pts/1    S+   16:43   0:00 grep --color=auto job
[1]   Terminated              control job1
[user@host ~]$ kill -9 5199
[user@host ~]$ ps aux | grep job
user   5205  0.0  0.1 222448  3124 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job3
user   5930  0.0  0.0 221860  1048 pts/1    S+   16:44   0:00 grep --color=auto job
[2]-  Killed                  control job2
[user@host ~]$ kill -SIGTERM 5205
user   5986  0.0  0.0 221860  1048 pts/1  S+  16:45  0:00 grep --color=auto job
[3]+  Terminated              control job3


# Control de procesos especificos
Use el comando pkill para enviar una señal a uno o mas procesos que coincidan con los criterios de seleccion. Los criterios de seleccion pueden ser un nombre de comando, un proceso que es propiedad de un usuario especifico o todos los procesos del sistema. Los procesos y las sesiones pueden señalizarse en forma individual o colectiva.

Debido a que el proceso inicial en una sesion de inicio de sesion (lider de sesion) esta diseñado para manipular las solicitudes de finalizacion de sesion e ignorar las señales de teclado involuntarias, la finalizacion de los procesos y shells de inicio de sesion de un usuario requiere de la señal SIGKILL.

Cuando un proceso esta en el estado T (detenido o en seguimiento), como despues de recibir una señal SIGSTOP, el proceso no puede responder a señales como SIGTERM, que es lo que envian los comandos pkill y killall de manera predeterminada. Como resultado, el proceso permanece en el estado T y se muestra en la salida de los comandos top y ps, incluso despues de usar el comando pkill.

Use el comando pgrep para identificar los numeros de PID que desea finalizar. Este comando funciona de manera similar al comando pkill, incluida la mayoria de las mismas opciones, excepto que el comando pgrep enumera los procesos en lugar de eliminarlos.

Use el comando pgrep con la opcion -l para enumerar los nombres de los procesos y sus ID. Use cualquiera de los comandos con la opcion -u para especificar el ID del usuario propietario de los procesos. En el siguiente ejemplo, se enumeran los procesos para el usuario bob y, luego, se envia la señal SIGKILL a todos los procesos de ese usuario.

ejemplo:

[root@host ~]# pgrep -l -u bob
6964 bash
6998 sleep
6999 sleep
7000 sleep
[root@host ~]# pkill -SIGKILL -u bob
[root@host ~]# pgrep -l -u bob

Cuando los procesos que requieren atencion estan en la misma sesion de inicio de sesion, es probable que no sea necesario finalizar todos los procesos de un usuario. Use el comando w para determinar la terminal de control para la sesion y, a continuacion, finalice solo los procesos con hagan referencia a la misma ID de terminal.

A menos que se especifique SIGKILL, el lider de sesion (en este caso, la shell de inicio de sesion Bash) manipula y supera de forma correcta la solicitud de finalizacion, pero finaliza todos los demas procesos de sesion.

Use la opcion -t para hacer coincidir los procesos con un ID de terminal especifico.

ejemplo:

[root@host ~]# pgrep -l -u bob
7391 bash
7426 sleep
7427 sleep
7428 sleep
[root@host ~]# w -u bob
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
bob      tty3                      18:37    5:04   0.03s  0.03s -bash
[root@host ~]# pkill -t tty3
[root@host ~]# pgrep -l -u bob
7391 bash
[root@host ~]# pkill -SIGKILL -t tty3
[root@host ~]# pgrep -l -u bob
[root@host ~]#

Importante:

Los administradores suelen usar SIGKILL.
Siempre es grave porque la señal SIGKILL no puede manipularse ni ignorarse. Sin embargo, obliga a la finalizacion sin permitir que el proceso terminado ejecute rutinas de autolimpieza. Red Hat recomienda enviar primero SIGTERM, a continuacion intentar con SIGINT y, solo si falla en ambos casos, volver a intentar con SIGKILL.

Puede aplicar el mismo proceso selectivo de finalizacion con las relaciones de proceso principal y adicional. Use el comando pstree para visualizar un arbol de proceso para el sistema o un solo usuario. Use el PID del proceso principal para finalizar todos los procesos secundarios creados. Esta vez, la shell de inicio de sesion Bash principal sobrevive porque la señal se dirige solo a sus procesos secundarios.

ejemplo:
[root@host ~]# pstree -p bob
bash(8391)─┬─sleep(8425)
           ├─sleep(8426)
           └─sleep(8427)
[root@host ~]# pkill -P 8391
[root@host ~]# pgrep -l -u bob
bash(8391)
[root@host ~]# pkill -SIGKILL -P 8391
[root@host ~]# pgrep -l -u bob
bash(8391)

# Señalamiento de multiples procesos

El comando killall puede señalar varios procesos segun su nombre de comando.

ejemplo:

[user@host ~]$ ps aux | grep job
5194  0.0  0.1 222448  2980 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job1
5199  0.0  0.1 222448  3132 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job2
5205  0.0  0.1 222448  3124 pts/1    S    16:39   0:00 /bin/bash /home/user/bin/control job3
5430  0.0  0.0 221860  1096 pts/1    S+   16:41   0:00 grep --color=auto job
[user@host ~]$ killall control
[1]   Terminated              control job1
[2]-  Terminated              control job2
[3]+  Terminated              control job3
[user@host ~]$

# Finalizacion de trabajos en segundo plano

Para finalizar trabajos en segundo plano, use el comando kill y especifique el número de trabajo.

Use el comando jobs para encontrar el numero de trabajo del proceso que desea finalizar.

[user@host ~]$ jobs
[1]-  Running                 sleep 500 &
[2]+  Running                 sleep 1000 &
[user@host ~]$

Finalice un trabajo especifico con el comando kill. Anteponga un prefijo al numero de trabajo con el signo de porcentaje (%).

[user@host ~]$ kill -SIGTERM %1
[user@host ~]$ jobs
[2]+  Running                 sleep 1000 &

# Usuarios de cierre de sesion administrativo

Es posible que deba cerrar la sesion de otros usuarios por diversos motivos. Algunos escenarios posibles: el usuario cometio una infraccion de seguridad; el usuario puede haber abusado de los recursos; el usuario puede tener un sistema que no responde; o el usuario tiene acceso inadecuado a los materiales. En estos casos, debe finalizar su sesion mediante el uso de señales de forma administrativa.

Primero, para cerrar la sesion de un usuario, identifique la sesion de inicio de sesion que se finalizara. Use el comando w para enumerar los inicios de sesion de usuario y los procesos actuales en ejecucion. Observe las columnas TTY y FROM para determinar las sesiones a cerrar.

Todas las sesiones de inicio de sesion de usuario estan asociadas a un dispositivo terminal (TTY). Si el nombre del dispositivo es pts/N, se trata de un pseudoterminal asociado con una ventana de terminal grafica o sesion remota de inicio de sesion. Si es ttyN, el usuario se encuentra en una consola del sistema, consola alternativa u otro dispositivo terminal conectado directamente.

ejemplo:

[user@host ~]$ w -f
 12:43:06 up 27 min,  5 users,  load average: 0.03, 0.17, 0.66
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
root     tty2                      12:26   14:58   0.04s  0.04s -bash
bob      tty3                      12:28   14:42   0.02s  0.02s -bash
user     pts/1    desktop.example.com 12:41    2.00s  0.03s  0.03s w
[user@host ~]$

Averigue cuanto tiempo un usuario estuvo en el sistema con la hora de inicio de sesion. Los recursos de CPU consumidos por los trabajos actuales, incluidas las tareas en segundo plano y los procesos adicionales, se encuentran en la columna JCPU para cada sesion. El consumo de CPU del proceso de primer plano actual esta en la columna PCPU.