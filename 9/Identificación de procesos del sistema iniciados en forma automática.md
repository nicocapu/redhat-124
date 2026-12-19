# Introduccion al daemon del sistema

El daemon systemd gestiona el proceso de inicio para Linux, incluido el inicio del servicio y la gestión de servicios en general. El daemon systemd activa los recursos del sistema, los daemons del servidor y otros procesos, tanto en el momento del arranque como en un sistema que está en funcionamiento.

Los daemons son procesos que esperan o se ejecutan en segundo plano y realizan diversas tareas. Generalmente, los daemons se inician automáticamente en el momento del arranque y continúan ejecutándose hasta que se apaga el sistema o usted los detiene manualmente. Por convención, los nombres de los daemon terminan con d.

Un servicio en el sentido de systemd a menudo se refiere a uno o más daemons. Sin embargo, iniciar o detener un servicio puede cambiar el estado del sistema una vez, sin dejar un proceso daemon en ejecución después (denominado oneshot).

En Red Hat Enterprise Linux, el primer proceso que se inicia (PID 1) es el daemon systemd, que aporta estas funciones:

* Capacidades de paralelización (inicio de múltiples servicios de forma simultánea), que aumentan la velocidad de arranque de un sistema.

* Inicio a pedido de los daemons sin necesidad de otro servicio.

* Gestion automatica de dependencias del servicio, que puede evitar largos tiempos de espera. Por ejemplo, un servicio que depende de una red no intenta iniciarse hasta que la red esté disponible.

* Metodo para realizar el seguimiento de los procesos relacionados en forma conjunta con el uso de los grupos de control de Linux.

# Descripcion de las unidades de servicio

Una systemd unidad es un concepto abstracto para definir objetos que el sistema sabe gestionar.

Las unidades estan representadas por archivos de configuracion, denominados archivos de unidad que encapsulan informacion sobre los servicios del sistema, los sockets de escucha y otros objetos relevantes para el sistema de inicio systemd.

Una unidad tiene un nombre y un tipo de unidad. El nombre proporciona una identidad unica a la unidad. El tipo de unidad permite agrupar unidades con otros tipos de unidades similares.

El daemon systemd usa unidades para gestionar diferentes tipos de objetos:

* Las unidades de servicio tienen una extension .service y representan servicios del sistema. Puede usar unidades de servicio para iniciar los daemons usados con mas frecuencia, como un servidor web.

* Las unidades de socket tienen una extension .socket y representan sockets de comunicacion entre procesos (IPC) que systemd debe monitorear. Si un cliente se conecta al socket, el gerente systemd iniciara un daemon y le pasara la conexion. Puede usar unidades socket para demorar el inicio de un servicio en el momento del arranque y para iniciar servicios usados con menos frecuencia a pedido.

* Las unidades de ruta tienen una extension .path y se usan para demorar la activacion de un servicio hasta que ocurra un cambio en el sistema de archivos especifico. Puede usar unidades de ruta para servicios que usan directorios de cola, como un sistema de impresion.

Para gestionar unidades, use el comando systemctl. Por ejemplo, el comando systemctl -t help permite visualizar los tipos de unidad disponibles. El comando systemctl puede abreviar los nombres de las unidades, las entradas de arbol de proceso y las descripciones de unidad.


# Enumeracion de unidades de servicio
Use el comando systemctl para analizar el estado actual del sistema. Por ejemplo, el siguiente comando enumera y ordena las paginas de todas las unidades de servicio cargadas actualmente.
ejemplo: 
[root@host ~]# systemctl list-units --type=service
UNIT                  LOAD    ACTIVE  SUB      DESCRIPTION
atd.service           loaded  active  running  Job spooling tools
auditd.service        loaded  active  running  Security Auditing Service
chronyd.service       loaded  active  running  NTP client/server
crond.service         loaded  active  running  Command Scheduler
dbus.service          loaded  active  running  D-Bus System Message Bus
...output omitted...

En este ejemplo, la opcion --type=service limita el tipo de unidades systemd a unidades de servicio. La salida tiene las siguientes columnas:

UNIT:
El nombre de la unidad de servicio.

LOAD:
Si el daemon systemd analizó adecuadamente la configuración de la unidad y cargó la unidad en la memoria.

ACTIVE:
El estado de activación de alto nivel de la unidad. Esta información indica si la unidad se inició de forma satisfactoria.

SUB:
El estado de activación de bajo nivel de la unidad. Esta información proporciona datos más detallados sobre la unidad. La información varía según el tipo de unidad, el estado y cómo se ejecuta la unidad.

DESCRIPTION:
La descripción breve de la unidad.

De manera predeterminada, el comando systemctl list-units --type=service enumera solamente las unidades de servicio con estados de activación active (activos). La opción systemctl list-units --all enumera todas las unidades de servicio, independientemente de los estados de activación. Use la opción --state= para filtrar los valores en los campos LOAD, ACTIVE o SUB.
ejemplo:
[root@host ~]# systemctl list-units --type=service --all
UNIT                          LOAD      ACTIVE   SUB     DESCRIPTION
  atd.service                 loaded    active   running Job spooling tools
  auditd.service              loaded    active   running Security Auditing ...
  auth-rpcgss-module.service  loaded    inactive dead    Kernel Module ...
  chronyd.service             loaded    active   running NTP client/server
  cpupower.service            loaded    inactive dead    Configure CPU power ...
  crond.service               loaded    active   running Command Scheduler
  dbus.service                loaded    active   running D-Bus System Message Bus
● display-manager.service     not-found inactive dead    display-manager.service
...output omitted...

El comando systemctl sin ningún argumento enumera las unidades que están cargadas y activas.
ejemplo:
[root@host ~]# systemctl
UNIT                                 LOAD   ACTIVE SUB       DESCRIPTION
proc-sys-fs-binfmt_misc.automount    loaded active waiting   Arbitrary...
sys-devices-....device               loaded active plugged   Virtio network...
sys-subsystem-net-devices-ens3.deviceloaded active plugged   Virtio network...
...output omitted...
-.mount                              loaded active mounted   Root Mount
boot.mount                           loaded active mounted   /boot
...output omitted...
systemd-ask-password-plymouth.path   loaded active waiting   Forward Password...
systemd-ask-password-wall.path       loaded active waiting   Forward Password...
init.scope                           loaded active running   System and Servi...
session-1.scope                      loaded active running   Session 1 of...
atd.service                          loaded active running   Job spooling tools
auditd.service                       loaded active running   Security Auditing...
chronyd.service                      loaded active running   NTP client/server
crond.service                        loaded active running   Command Scheduler
...output omitted...

El comando systemctl con la opción list-units muestra las unidades que el servicio systemd intenta analizar y cargar en la memoria. Esta opción no muestra los servicios que están instalados pero no habilitados. Puede usar el comando systemctl con la opción list-unit-files para ver el estado de todos los archivos de unidad instalados:

[root@host ~]# systemctl list-unit-files --type=service
UNIT FILE                         STATE       VENDOR PRESET
arp-ethers.service                disabled    disabled
atd.service                       enabled     enabled
auditd.service                    enabled     enabled
auth-rpcgss-module.service        static      -
autovt@.service                   alias       -
blk-availability.service          disabled    disabled
...output omitted...

En la salida del comando systemctl list-unit-files, algunas entradas comunes para el campo STATE son enabled, disabled, static y masked. Todos los valores STATE se enumeran en las páginas del manual de comandos systemctl.

# Visualizacion de los estados de servicio

Vea el estado de una unidad con el comando systemctl status name.type. Si se omite el tipo de unidad, el comando espera una unidad de servicio con ese nombre.

[root@host ~]# systemctl status sshd.service
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2022-03-14 05:38:12 EDT; 25min ago
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1114 (sshd)
      Tasks: 1 (limit: 35578)
     Memory: 5.2M
        CPU: 64ms
     CGroup: /system.slice/sshd.service
             └─1114 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Mar 14 05:38:12 workstation systemd[1]: Starting OpenSSH server daemon...
Mar 14 05:38:12 workstation sshd[1114]: Server listening on 0.0.0.0 port 22.
Mar 14 05:38:12 workstation sshd[1114]: Server listening on :: port 22.
Mar 14 05:38:12 workstation systemd[1]: Started OpenSSH server daemon.
...output omitted...

Algunos campos de la salida del comando systemctl con la opción status:

Tabla 9.1. Información de la unidad de servicio

Campo /	Descripción
Loaded /	Si la unidad de servicio está cargada en la memoria
Active /	Si la unidad de servicio se está ejecutando y, de ser así, por cuánto tiempo lo ha hecho
Docs /	Dónde encontrar más información sobre el servicio
Main PID /	El ID de proceso principal del servicio, incluido el nombre del comando
Status /	Más información sobre el servicio
Process /	Más información sobre los procesos relacionados
CGroup /	Más información sobre los grupos de control relacionados

No todos estos campos están siempre presentes en la salida del comando.

Las palabras clave en la salida del estado indican el estado del servicio:

Tabla 9.2. Estados de servicio en la salida de systemctl

Palabra clave /	Descripción
loaded /	Se procesa el archivo de configuración de la unidad.
active (running) /	El servicio se está ejecutando con procesos continuos.
active (exited) /	El servicio completó correctamente la configuración de una sola vez.
active (waiting) /	El servicio está en ejecución, pero a la espera de un evento.
inactive /	El servicio no se está ejecutando.
enabled /	El servicio se inicia en el momento del arranque.
disabled /	El servicio no está configurado para iniciarse en el momento del arranque.
static /	El servicio no puede habilitarse, pero puede iniciarse por una unidad habilitada en forma automática.

Nota: 
El comando systemctl status NAME reemplaza al comando service NAME status de Red Hat Enterprise Linux 6 y versiones anteriores.

# Verificacion del estado de un servicio

El comando systemctl verifica los estados específicos de un servicio. Por ejemplo, use el comando systemctl con la opción is-active para verificar que la unidad de servicio se encuentre activa (en ejecución):

[root@host ~]# systemctl is-active sshd.service
active

El comando devuelve el estado de la unidad de servicio, el cual generalmente es active o inactive.

Ejecute el comando systemctl con la opción is-enabled para verificar si una unidad de servicio está habilitada para iniciarse automáticamente durante el arranque del sistema:

[root@host ~]# systemctl is-enabled sshd.service
enabled

El comando informa si la unidad de servicio está habilitada para iniciarse en el momento del arranque y el estado generalmente es enabled o disabled.

Para verificar si la unidad falló durante el arranque, ejecute el comando systemctl con la opción is-failed:

[root@host ~]# systemctl is-failed sshd.service
active

El comando informa active si el servicio está ejecutándose correctamente o failed si se ha producido un error durante el arranque. Si la unidad se detuvo, devuelve unknown o inactive.

Para enumerar todas las unidades que han presentado un error, ejecute el comando systemctl --failed --type=service.

