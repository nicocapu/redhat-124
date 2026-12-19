# Descripcion del promedio de carga

El promedio de carga es una medida que proporciona el kernel de Linux para representar la carga percibida del sistema durante un periodo de tiempo. Puede usarse como un indicador aproximado de cuantas solicitudes de recursos del sistema están pendientes y para determinar si la carga del sistema aumenta o disminuye.

El kernel recoge la cantidad de carga actual cada cinco segundos en funcion de la cantidad de procesos en estados ejecutables e ininterrumpidos. Este numero se acumula y se informa como un promedio movil exponencial en los ultimos 1, 5 y 15 minutos.

# Calculo del promedio de carga

El promedio de carga representa la carga del sistema percibida durante un periodo de tiempo. Linux determina la carga promedio al informar cuantos procesos estan listos para ejecutarse en una CPU y cuantos procesos estan esperando que se complete la E/S del disco o de la red.

La cantidad de carga es un promedio en ejecucion de la cantidad de procesos que estan listos para ejecutarse (estado en proceso R) o la cantidad de procesos que estan esperando a que finalice la E/S (estado en proceso D).

Algunos sistemas UNIX solo tienen en cuenta el uso de la CPU o la longitud de la cola de ejecucion para indicar la carga del sistema. Linux tambien incluye el uso del disco o de la red porque el uso elevado de estos recursos puede tener un impacto tan significativo en el rendimiento del sistema como la carga de la CPU. Para promedios altos de carga con actividad minima de CPU, se debe examinar la actividad del disco y de la red.

El promedio de carga es una medida aproximada de cuantos procesos estan actualmente esperando a que se complete una solicitud antes de ejecutar otra tarea. La solicitud puede ser tiempo de CPU para ejecutar el proceso. Como alternativa, la solicitud puede ser para que se complete una operacion critica de E/S del disco, y el proceso no se puede ejecutar en la CPU hasta que la solicitud se complete, incluso si la CPU esta inactiva. De cualquier manera, la carga del sistema se ve afectada, y el sistema parece funcionar mas lentamente porque los procesos estan esperando para ejecutarse.

# Interpretacion de los valores del promedio de carga

El comando uptime es una forma de mostrar el promedio de carga actual. Imprime la hora actual, cuanto tiempo ha estado funcionando la maquina, cuantas sesiones de usuario se estan ejecutando y el promedio de carga actual.
ejemplo:
[user@host ~]$ uptime
 15:29:03 up 14 min,  2 users,  load average: 2.92, 4.48, 5.20

Los tres valores del promedio de carga representan la carga durante los ultimos 1, 5 y 15 minutos. Indica si la carga del sistema parece estar subiendo o bajando.

Si el promedio de carga aumenta principalmente debido a procesos que estan esperando a la CPU, puede calcular el valor de carga aproximado por CPU para determinar si el sistema esta experimentando una espera significativa.

Use el comando lscpu para determinar la cantidad de CPU presentes en un sistema.

En el siguiente ejemplo, el sistema es un sistema de un solo socket de doble nucleo con dos hyperthreads por nucleo. Linux tratara esta configuracion de CPU como un sistema de cuatro CPU para fines de programacion.

ejemplo:
[user@host ~]$ lscpu
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              4
On-line CPU(s) list: 0-3
Thread(s) per core:  2
Core(s) per socket:  2
Socket(s):           1
NUMA node(s):        1
...output omitted...

Imagine por un momento que la unica contribucion a la cantidad de carga proviene de procesos que necesitan tiempo de CPU. Puede entonces dividir los valores promedios de carga que se muestran por el numero de CPU logicas en el sistema. Un valor por debajo de 1 indica uso de recursos adecuado y tiempos de espera minimos. Un valor por encima de 1 indica saturacion de recursos y cierto retraso en el procesamiento.

ejemplo:
# From lscpu, the system has four logical CPUs, so divide by 4:
#                               load average: 2.92, 4.48, 5.20
#           divide by number of logical CPUs:    4     4     4
#                                             ----  ----  ----
#                       per-CPU load average: 0.73  1.12  1.30
#
# This system's load average appears to be decreasing.
# With a load average of 2.92 on four CPUs, all CPUs were in use ~73% of the time.
# During the last 5 minutes, the system was overloaded by ~12%.
# During the last 15 minutes, the system was overloaded by ~30%.

Una cola de CPU inactiva tiene una cantidad de carga de 0. Cada proceso que espera a una CPU agrega un recuento de 1 a la cantidad de carga. Si un proceso se esta ejecutando en una CPU, la cantidad de carga es 1 y el recurso (la CPU) esta en uso, pero no hay solicitudes en espera. Si ese proceso se esta ejecutando durante un minuto entero, su contribucion al promedio de carga de un minuto sera 1.

Sin embargo, los procesos en suspension ininterrumpida para E/S criticas debido a un disco o recurso de red ocupados se incluyen tambien en el recuento y aumentan el promedio de carga. Si bien no es una indicacion del uso de la CPU, estos procesos se agregan al recuento de la cola porque esperan recursos y no pueden ejecutarse en una CPU hasta que obtienen esos recursos. Esta metrica sigue siendo una carga del sistema debido a las limitaciones de recursos que estan haciendo que los procesos no se ejecuten.

Hasta que no se produce una saturacion del recurso, un promedio de carga se mantiene por debajo de 1, dado que las tareas rara vez se encuentran en las colas de espera. El promedio de carga solo aumenta cuando la saturacion del recurso provoca que las solicitudes se mantengan en cola y sean contadas por la rutina del calculo de carga. Cuando el uso del recurso se aproxima al 100%, cada solicitud adicional comienza a experimentar un tiempo de espera del servicio.

# Monitoreo del proceso en tiempo real

El comando top es una vista dinámica de los procesos del sistema, que muestra un encabezado del resumen seguido de un proceso o lista de hilos. A diferencia del resultado estático del comando ps, el comando top continuamente se actualiza a un intervalo configurable y ofrece capacidades de reorganización, ordenado y resaltado de columnas. Puede realizar cambios persistentes en la configuración de top. Las columnas de salida predeterminadas top son las siguientes:

* El ID del proceso (PID).

* El nombre de usuario del propietario del proceso (USER).

* La memoria virtual (VIRT) es toda la memoria que usa el proceso, incluido el conjunto residente, las librerías compartidas y cualquier página de memoria asignada o intercambiada (etiquetado como VSZ en el comando ps).

* La memoria residente (RES) es la memoria física que usa el proceso, incluido cualquier objeto residente compartido (etiquetado como RSS en el comando ps).

* El estado del proceso (S) puede ser uno de los siguientes estados:

    * D = Suspensión ininterrumpida

    * R = En ejecución o ejecutable

    * S = En espera

    * T = Detenido o en seguimiento

    * Z = Zombie

* El tiempo de CPU (TIME) es el tiempo total de procesamiento desde que comenzó el proceso. Se puede alternar para incluir el tiempo acumulativo de todos los procesos adicionales.

* El nombre del comando de proceso (COMMAND).

# Pulsaciones de tecla fundamentales en el comando top

Clave /	Propósito
? o h /	Ayudar en pulsaciones de tecla interactiva.
l, t, m /	Alternar entre carga, subprocesos y líneas de encabezado de la memoria.
1 /	Alternar mostrando CPU individuales o un resumen de todas las CPU en el encabezado.
s /	Cambiar la tasa de actualización (pantalla) en segundos decimales (como 0.5, 1, 5).
b /	Alternar resaltado reverso para procesos Running; solo negrita de manera predeterminada.
Shift+b /	Permite el uso de negrita en la visualización, en el encabezado y en los procesos En ejecución.
Shift+h /	Alternar subprocesos; mostrar resumen del proceso o subprocesos individuales.
u, Shift+u /	Filtrar por cualquier nombre de usuario (eficaz, real).
Shift+m /	Ordenar procesos enumerados por uso de memoria, en orden decreciente.
Shift+p /	Ordenar procesos enumerados por uso del procesador, en orden decreciente.
k /	Finalizar un proceso. Cuando recibe un aviso, ingresar PID, luego signal.
r /	Ejecute el comando renice para un proceso. Cuando recibe un aviso, ingresar PID, luego nice_value.
Shift+w /	Escribir (guardar) la configuración actual de lo mostrado para usarse en el próximo reinicio de top.
q /	Salir.
f /	Gestione las columnas al habilitar o deshabilitar los campos. También puede configurar el campo de ordenamiento para top.

