[student@workstation ~]$ lab start processes-monitor
Instrucciones

En la máquina workstation, abra dos ventanas de terminal, una al lado de la otra. En esta sección, estos terminales se denominan izquierdo y derecho. En cada terminal, inicie sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$

En la shell de terminal izquierda, cree el directorio /home/student/bin. Cree un script de shell denominado monitor en el nuevo directorio para generar una carga artificial de la CPU. Haga el archivo de script monitor ejecutable.

Cree el directorio /home/student/bin.

[student@servera ~]$ mkdir /home/student/bin

Cree el archivo de script en el directorio /home/student/bin con el contenido mostrado.

[student@servera ~]$ vim /home/student/bin/monitor
#!/bin/bash
while true
do
  var=1
  while (( var < 60000 ))
  do
    var=$(( var + 1 ))
  done
  sleep 1
done

Nota:
El script monitor se ejecuta hasta que el proceso se termine. Genera carga artificial de CPU al realizar sesenta mil cálculos de suma. Después de generar la carga de CPU, se inactiva durante un segundo, restablece la variable y se repite.

Haga el archivo monitor ejecutable.

[student@servera ~]$ chmod a+x /home/student/bin/monitor

En la shell de terminal derecha, ejecute el comando top. Cambie el tamaño de la ventana para ver el contenido del comando.

[student@servera ~]$ top
top - 12:13:03 up 11 days, 58 min,  3 users,  load average: 0.00, 0.00, 0.00
Tasks: 113 total,   2 running, 111 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.2 us,  0.0 sy,  0.0 ni, 99.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :   1829.4 total,   1377.3 free,    193.9 used,    258.2 buff/cache
MiB Swap:   1024.0 total,   1024.0 free,      0.0 used.   1476.1 avail Mem

PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
5861 root      20   0       0      0      0 I   0.3   0.0   0:00.71 kworker/1:3-events
6068 student   20   0  273564   4300   3688 R   0.3   0.2   0:00.01 top
   1 root      20   0  178680  13424   8924 S   0.0   0.7   0:04.03 systemd
   2 root      20   0       0      0      0 S   0.0   0.0   0:00.03 kthreadd
   3 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 rcu_gp
...output omitted...

En la shell de terminal izquierda, verifique la cantidad de CPU lógicas de esta máquina virtual.

[student@servera ~]$ lscpu
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              2
...output omitted...

En la shell de terminal izquierda, ejecute una sola instancia del archivo ejecutable monitor en segundo plano.

[student@servera ~]$ monitor &
[1] 6071

En la shell de terminal derecha, monitoree el comando top. Presione las teclas l, t y m en forma individual para alternar la carga, los subprocesos y las líneas del encabezado de memoria. Después de observar este comportamiento, asegúrese de que se muestren todos los encabezados.

Anote el ID de proceso (PID) para el proceso monitor. Observe el porcentaje de CPU para el proceso, que se espera que sea alrededor del 15 % o el 25 %.

[student@servera ~]$ top
PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
071 student   20   0  222448   2964   2716 S  18.7   0.2   0:27.35 monitor
...output omitted...

Observe los promedios de carga. El valor promedio de carga de un minuto actualmente es inferior a 1. El valor observado puede estar afectado por la contención del recurso desde otra máquina virtual o el host virtual.

top - 12:23:45 up 11 days,  1:09,  3 users,  load average: 0.21, 0.14, 0.05

En la shell de terminal izquierda, ejecute una segunda instancia del archivo ejecutable monitor en segundo plano.

[student@servera ~]$ monitor &
[2] 6498

En la shell de terminal derecha, anote el ID de proceso (PID) para el segundo proceso de monitor. Observe el porcentaje de CPU para el proceso, que también se espera que sea entre el 15 % y el 25 %.

[student@servera ~]$ top
 PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
6071 student   20   0  222448   2964   2716 S  19.0   0.2   1:36.53 monitor
6498 student   20   0  222448   2996   2748 R  15.7   0.2   0:16.34 monitor
...output omitted...

Observe de nuevo el promedio de carga de un minuto, que todavía es inferior a 1. Espere al menos un minuto para que el cálculo se adapte a la carga de trabajo nueva.

top - 12:27:39 up 11 days,  1:13,  3 users,  load average: 0.36, 0.25, 0.11

En la shell de terminal izquierda, ejecute una tercera instancia del archivo ejecutable monitor en segundo plano.

[student@servera ~]$ monitor &
[3] 6881

En la shell de terminal derecha, anote el ID de proceso (PID) para el tercer proceso de monitor. Observe el porcentaje de CPU para el proceso que se espera que sea entre el 15 % y el 25 %.

[student@servera ~]$ top
 PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
6881 student   20   0  222448   3032   2784 S  18.6   0.2   0:11.48 monitor
6498 student   20   0  222448   2996   2748 S  15.6   0.2   0:47.86 monitor
6071 student   20   0  222448   2964   2716 S  18.1   0.2   2:07.86 monitor

Para que el promedio de carga sea superior a 1, debe iniciar más procesos de monitor. La configuración del aula tiene dos CPU, por lo que solo tres procesos no son suficientes para alterarla. Inicie tres procesos monitor más en segundo plano. Observe de nuevo el promedio de carga de un minuto, que ahora se espera que sea superior a 1. Espere al menos un minuto para que el cálculo se adapte a la carga de trabajo nueva.

[student@servera ~]$ monitor &
[4] 10708
[student@servera ~]$ monitor &
[5] 11122
[student@servera ~]$ monitor &
[6] 11338
top - 12:42:32 up 11 days,  1:28,  3 users,  load average: 1.23, 2.50, 1.54

Una vez que haya finalizado de observar los valores promedio de carga, finalice cada uno de los procesos monitor desde el comando top.

En la terminal de shell derecha, presione k para observar el prompt que está debajo de los encabezados y arriba de las columnas.

...output omitted...
PID to signal/kill [default pid = 11338]

El prompt elige los procesos monitor en la parte superior de la lista. Presione Enter para finalizar el proceso.

...output omitted...
Send pid 11338 signal [15/sigterm]

Presione Enter de nuevo para confirmar la señal SIGTERM 15.

Verifique que el proceso seleccionado ya no esté presente en el comando top. Si el PID existe, repita estos pasos para finalizar los procesos y sustituya la señal SIGKILL 9 cuando se le solicite.

 6498 student   20   0  222448   2996   2748 R  22.9   0.2   5:31.47 monitor
 6881 student   20   0  222448   3032   2784 R  21.3   0.2   4:54.47 monitor
11122 student   20   0  222448   2984   2736 R  15.3   0.2   2:32.48 monitor
 6071 student   20   0  222448   2964   2716 S  15.0   0.2   6:50.90 monitor
10708 student   20   0  222448   3032   2784 S  14.6   0.2   2:53.46 monitor

Repita el paso anterior para cada instancia del proceso monitor restante. Verifique que no quede ningún proceso monitor en el comando top.

En la shell de terminal derecha, presione q para salir del comando top. Cierre el terminal derecho.

Regrese a la máquina workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$

Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish processes-monitor