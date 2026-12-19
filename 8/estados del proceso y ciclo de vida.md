Nombre /	Indicador /	Nombre y descripción del estado definido por el kernel
* En ejecucion/
	R /	TASK_RUNNING: El proceso se esta ejecutando en una CPU o se encuentra en espera de su ejecucion. El proceso puede estar ejecutando rutinas del usuario o rutinas del kernel (llamadas del sistema); tambien puede estar en cola y listo cuando este en el estado En ejecucion (o Ejecutable).

* En espera/	
    S/	TASK_INTERRUPTIBLE: El proceso se encuentra en espera de que se de cierta condicion: una solicitud de hardware, el acceso a un recurso del sistema o una señal. Cuando un evento o una señal cumplen con la condicion, el proceso regresa al estado En ejecucion.

    D/	TASK_UNINTERRUPTIBLE: Este proceso tambien se encuentra En espera, pero a diferencia del estado S, no responde a las señales. Solo se usa cuando la interrupcion del proceso puede dar lugar a un estado imprevisto del dispositivo.

    K/	TASK_KILLABLE: Igual al estado D ininterrumpido, solo que modificado para permitir que la tarea en espera responda a la señal de finalizar (salida completa). Las utilidades suelen mostrar procesos anulables como el estado D.

    I/	TASK_REPORT_IDLE: Un subconjunto del estado D. El kernel no cuenta estos procesos cuando calcula el promedio de carga. Se utiliza para subprocesos de kernel. Se establecen los indicadores TASK_UNINTERRUPTABLE y TASK_NOLOAD. De manera similar a TASK_KILLABLE, tambien es un subconjunto del estado D. Acepta señales fatales.

* Detenido/
	T/	TASK_STOPPED: El proceso se ha Detenido, generalmente porque otro usuario u otro proceso lo señalizo. Otra señal puede hacer que el proceso continue (se reanude) y regrese al estado En ejecucion.

    T/	TASK_TRACED: Un proceso que se esta depurando tambien se encuentra temporalmente detenido y comparte el mismo indicador de estado T.

* Zombie/
	Z/	EXIT_ZOMBIE: Un proceso adicional señala su proceso principal cuando finaliza. Se liberan todos los recursos, menos la identidad del proceso (PID).

    X/	EXIT_DEAD: Cuando el proceso principal limpia (obtiene) la estructura del proceso adicional restante, el proceso se libera completamente. Este estado no puede observarse en utilidades de listas de procesos.

# Importancia de los estados del proceso
Al solucionar problemas de un sistema, es importante comprender como se comunica el kernel con los procesos y como los procesos se comunican entre si. El sistema asigna un estado a cada proceso nuevo. La columna S del comando top o la columna STAT del comando ps muestra el estado de cada proceso. En un sistema de una sola CPU, solo se puede ejecutar un proceso a la vez. Es posible ver varios procesos con un estado de R. Sin embargo, no todos los procesos se ejecutan consecutivamente; algunos de ellos estan en estado de espera.

[user@host ~]$ top
PID USER  PR  NI    VIRT    RES    SHR S  %CPU  %MEM   TIME+    COMMAND
2259 root 20   0  270856  40316   8332 S   0.3   0.7   0:00.25  sssd_kcm
   1 root 20   0  171820  16140  10356 S   0.0   0.3   0:01.62  systemd
   2 root 20   0       0      0      0 S   0.0   0.0   0:00.00  kthreadd
...output omitted...
[user@host ~]$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
...output omitted...
root         2  0.0  0.0      0     0 ?        S    11:57   0:00 [kthreadd]
student   3448  0.0  0.2 266904  3836 pts/0    R+   18:07   0:00 ps aux
...output omitted...
Use señales para suspender, detener, reanudar, finalizar o interrumpir procesos. Los procesos pueden captar señales del kernel, otros procesos y otros usuarios en el mismo sistema. Las señales se analizan posteriormente en este capitulo.

# Lista de procesos
El comando ps se usa para elaborar una lista con información detallada de los procesos actuales.

* La identificacion del usuario (UID) que determina los privilegios del proceso

* La identificacion del proceso (PID) unica

* Cantidad de CPU usada y tiempo real transcurrido

* Cantidad de memoria asignada

* La ubicacion del proceso stdout, conocida como terminal de control

* El estado del proceso actual

La combinacion comun del comando ps con la opcion aux muestra todos los procesos, incluidos los procesos sin un terminal de control. Una lista extensa (opciones lax) proporciona mas detalles y da resultados mas rapido al evitar las busquedas de nombre de usuario. La sintaxis de UNIX similar usa las opciones -ef para la visualizacion de todos los procesos. En los siguientes ejemplos, los subprocesos programados del kernel se muestran entre parentesis en la parte superior de la lista.

ejemplo:

user@host ~]$ ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.1  0.2 171820 16140 ?        Ss   16:47   0:01 /usr/lib/systemd/systemd ...
root           2  0.0  0.0      0     0 ?        S    16:47   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        I<   16:47   0:00 [rcu_gp]
root           4  0.0  0.0      0     0 ?        I<   16:47   0:00 [rcu_par_gp]
root           6  0.0  0.0      0     0 ?        I<   16:47   0:00 [kworker/0:0H-events_highpri]
...output omitted...
[user@host ~]$ ps lax
F   UID     PID    PPID PRI  NI    VSZ   RSS WCHAN  STAT TTY  TIME COMMAND
4     0       1       0  20   0 171820 16140 -      Ss   ?    0:01 /usr/lib/systemd/systemd ...
1     0       2       0  20   0      0     0 -      S    ?    0:00 [kthreadd]
1     0       3       2   0 -20      0     0 -      I<   ?    0:00 [rcu_gp]
1     0       4       2   0 -20      0     0 -      I<   ?    0:00 [rcu_par_gp]
1     0       6       2   0 -20      0     0 -      I<   ?    0:00 [kworker/0:0H-events_highpri]
...output omitted...
[user@host ~]$ ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root           1       0  0 16:47 ?        00:00:01 /usr/lib/systemd/systemd ...
root           2       0  0 16:47 ?        00:00:00 [kthreadd]
root           3       2  0 16:47 ?        00:00:00 [rcu_gp]
root           4       2  0 16:47 ?        00:00:00 [rcu_par_gp]
root           6       2  0 16:47 ?        00:00:00 [kworker/0:0H-events_highpri]
...output omitted...

De manera predeterminada, el comando ps sin opciones selecciona todos los procesos con la identificacion de usuario efectivo (EUID) del usuario actual y selecciona los procesos que estan asociados con la terminal en la que se ejecuta el comando. Los procesos zombies se enumeran con la etiqueta exiting o defunct.

Puede usar el comando ps con la opcion --forest para mostrar los procesos en formato de arbol para que pueda ver las relaciones entre el proceso principal y los procesos adicionales.

La salida predeterminada del comando ps se ordena por numero de ID de proceso. A primera vista, puede parecer que la salida usa un orden cronologico, pero el kernel vuelve a usar los ID de procesos, por lo que el orden esta menos estructurado de lo que parece. Use el comando ps con las opciones -O o --sort para ordenar la salida. El orden de visualizacion coincide con el de la tabla de procesos del sistema, que vuelve a usar las filas cuando los procesos finalizan.