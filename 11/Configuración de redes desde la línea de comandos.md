Describir el servicio NetworkManager
El servicio NetworkManager monitorea y gestiona la configuración de red de un sistema. En el entorno gráfico GNOME, un subprograma del área de notificación muestra la configuración de red y la información de estado que se recibe del daemon NetworkManager. Puede interactuar con el servicio NetworkManager a través de la línea de comandos o con herramientas gráficas. Los archivos de configuración de servicio están almacenados en el directorio /etc/NetworkManager/system-connections/.

El servicio NetworkManager gestiona de manera dinámica dispositivos y conexiones de red. Un dispositivo es una interfaz de red física o virtual que proporciona tráfico de red. Una conexión tiene ajustes de configuración relacionados para un solo dispositivo de red. Una conexión también se conoce como perfil de red. Cada conexión debe tener un nombre o ID único, que puede coincidir con el nombre del dispositivo que configura.

Un solo dispositivo puede tener varias configuraciones de conexión y cambiar entre ellas, pero solo una conexión puede estar activa por dispositivo. Por ejemplo, un dispositivo inalámbrico de computadora portátil puede configurar una dirección IP fija para su uso en un sitio de trabajo seguro en una conexión, pero puede configurar una segunda conexión con una dirección automatizada y una red privada virtual (VPN) para acceder a la misma red de la empresa desde casa.

Importante
A partir de Red Hat Enterprise Linux 8, los archivos de configuración de formato ifcfg y el directorio /etc/sysconfig/network-scripts/ están obsoletos. NetworkManager ahora usa un formato de archivo de clave de estilo INI, que es una estructura de par de clave-valor para organizar las propiedades. NetworkManager almacena perfiles de red en el directorio /etc/NetworkManager/system-connections/. Para compatibilidad con versiones anteriores, las conexiones de formato ifcfg en el directorio /etc/sysconfig/network-scripts/ aún se reconocen y cargan.

Visualización de información de redes
Use la utilidad nmcli para crear y editar archivos de conexión desde la línea de comandos. El comando nmcli device status muestra el estado de todos los dispositivos de red:

[user@host ~]$ nmcli dev status
DEVICE  TYPE      STATE         CONNECTION
eno1    ethernet  connected     eno1
ens3    ethernet  connected     static-ens3
eno2    ethernet  disconnected  --
lo      loopback  unmanaged     --
Nota
Puede abreviar nmcli objetos y acciones. Por ejemplo, puede abreviar nmcli device disconnect como nmcli dev dis y abreviar nmcli connection modify como nmcli con mod. La abreviatura puede ser tan corta como una sola letra, siempre y cuando use suficientes caracteres para identificar de manera única el objeto que se debe gestionar.

El comando nmcli connection show muestra una lista de todas las conexiones. Use la opción --active para enumerar solo las conexiones activas.

[user@host ~]$ nmcli con show
NAME         UUID                                  TYPE            DEVICE
eno2         ff9f7d69-db83-4fed-9f32-939f8b5f81cd  802-3-ethernet  --
static-ens3  72ca57a2-f780-40da-b146-99f71c431e2b  802-3-ethernet  ens3
eno1         87b53c56-1f5d-4a29-a869-8a7bdaf56dfa  802-3-ethernet  eno1
[user@host ~]$ nmcli con show --active
NAME         UUID                                  TYPE            DEVICE
static-ens3  72ca57a2-f780-40da-b146-99f71c431e2b  802-3-ethernet  ens3
eno1         87b53c56-1f5d-4a29-a869-8a7bdaf56dfa  802-3-ethernet  eno1
Adición de una conexión de red
El comando nmcli connection add se usa para agregar conexiones de red. Los datos para la conexión de red agregada se almacenan en el directorio /etc/NetworkManager/system-connections/ como un archivo con el sufijo .nmconnection.

El siguiente ejemplo agrega la conexión eno2 del tipo ethernet para la interfaz de red eno2.

[root@host ~]# nmcli con add con-name eno2 \
type ethernet ifname eno2
Connection 'eno2' (8159b66b-3c36-402f-aa4c-2ea933c7a5ce) successfully added
El siguiente ejemplo crea la conexión eno3 del tipo ethernet para la interfaz de red eno3 con una configuración de red IPv4 estática. Este comando configura la dirección IP 192.168.0.5 con un prefijo de red de /24 y una puerta de enlace de red de 192.168.0.254. El comando nmcli connection add falla si el nombre de conexión que intenta agregar existe.

[root@host ~]# nmcli con add con-name eno3 type ethernet ifname eno3 \
ipv4.method manual ipv4.addresses 192.168.0.5/24 ipv4.gateway 192.168.0.254
El siguiente ejemplo crea la conexión eno4 para el dispositivo eno4 con direcciones IPv6 e IPv4 estáticas. Este comando configura la dirección IPv6 2001:db8:0:1::c000:207 con el prefijo de red /64 y la dirección 2001:db8:0:1::1 como puerta de enlace predeterminada. Este comando también configura la dirección IPv4 192.0.2.7 con el prefijo de red /24 y la dirección 192.0.2.1 como puerta de enlace predeterminada.

[root@host ~]# nmcli con add con-name eno4 type ethernet ifname eno4 \
ipv6.addresses 2001:db8:0:1::c000:207/64 ipv6.gateway 2001:db8:0:1::1 \
ipv6.method manual ipv4.addresses 192.0.2.7/24 ipv4.gateway 192.0.2.1 \
ipv4.method manual
Gestión de las conexiones de red
El comando nmcli connection up activa una conexión de red en el dispositivo al que está unido. La activación de una conexión de red requiere el nombre de la conexión, no el nombre del dispositivo.

[user@host ~]$ nmcli con show
NAME         UUID                                  TYPE            DEVICE
static-ens3  72ca57a2-f780-40da-b146-99f71c431e2b  802-3-ethernet  --
static-ens5  87b53c56-1f5d-4a29-a869-8a7bdaf56dfa  802-3-ethernet  --
[root@host ~]# nmcli con up static-ens3
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/2)
El comando nmcli device disconnect desconecta el dispositivo de red y cierra la conexión.

[root@host ~]# nmcli dev disconnect ens3
Importante
Use nmcli device disconnect para detener el tráfico en una interfaz de red y desactivar la conexión.

Debido a que la mayoría de las conexiones habilitan el parámetro autoconnect, el comando nmcli connection down no es efectivo para detener el tráfico. Si bien la conexión se desactiva, la conexión automática reactiva inmediatamente la conexión si el dispositivo está activo y disponible. La conexión automática es un comportamiento deseado porque mantiene las conexiones a través de cortes de red temporales.

Al desconectar el dispositivo en la conexión, se fuerza la desconexión de la conexión hasta que el dispositivo se vuelva a conectar.

Actualización de la configuración de conexión de red
Las conexiones del servicio NetworkManager tienen dos tipos de ajustes. Hay propiedades de conexión estáticas, configuradas por el administrador y almacenadas en los archivos de configuración en /etc/NetworkManager/system-connections/*.nmconnection. Las propiedades de conexión dinámica se solicitan desde un servidor DHCP y no se almacenan de forma persistente.

Para enumerar la configuración actual de una conexión, use el comando nmcli connection show. Las configuraciones en minúsculas son propiedades estáticas que el administrador puede cambiar. Las configuraciones en mayúscula son configuraciones activas que se usan provisoriamente para esta instancia de la conexión.

[root@host ~]# nmcli con show static-ens3
connection.id:                          static-ens3
connection.uuid:                        87b53c56-1f5d-4a29-a869-8a7bdaf56dfa
connection.interface-name:              --
connection.type:                        802-3-ethernet
connection.autoconnect:                 yes
connection.timestamp:                   1401803453
connection.read-only:                   no
connection.permissions:
connection.zone:                        --
connection.master:                      --
connection.slave-type:                  --
connection.secondaries:
connection.gateway-ping-timeout:        0
802-3-ethernet.port:                    --
802-3-ethernet.speed:                   0
802-3-ethernet.duplex:                  --
802-3-ethernet.auto-negotiate:          yes
802-3-ethernet.mac-address:             CA:9D:E9:2A:CE:F0
802-3-ethernet.cloned-mac-address:      --
802-3-ethernet.mac-address-blacklist:
802-3-ethernet.mtu:                     auto
802-3-ethernet.s390-subchannels:
802-3-ethernet.s390-nettype:            --
802-3-ethernet.s390-options:
ipv4.method:                            manual
ipv4.dns:                               192.168.0.254
ipv4.dns-search:                        example.com
ipv4.addresses:                         { ip = 192.168.0.2/24,
                                          gw = 192.168.0.254 }
ipv4.routes:
ipv4.ignore-auto-routes:                no
ipv4.ignore-auto-dns:                   no
ipv4.dhcp-client-id:                    --
ipv4.dhcp-send-hostname:                yes
ipv4.dhcp-hostname:                     --
ipv4.never-default:                     no
ipv4.may-fail:                          yes
ipv6.method:                            manual
ipv6.dns:                               2001:4860:4860::8888
ipv6.dns-search:                        example.com
ipv6.addresses:                         { ip = 2001:db8:0:1::7/64,
                                          gw = 2001:db8:0:1::1 }
ipv6.routes:
ipv6.ignore-auto-routes:                no
ipv6.ignore-auto-dns:                   no
ipv6.never-default:                     no
ipv6.may-fail:                          yes
ipv6.ip6-privacy:                       -1 (unknown)
ipv6.dhcp-hostname:                     --
...output omitted...
Use el comando nmcli connection modify para actualizar la configuración de conexión. Estos cambios se guardan en el archivo /etc/NetworkManager/system-connections/name.nmconnection. Consulte la página del manual nm-settings(5) para conocer las configuraciones disponibles.

Use el siguiente comando para actualizar la conexión static-ens3 para establecer la dirección IPv4 192.0.2.2/24 y la puerta de enlace predeterminada 192.0.2.254. Use el parámetro nmcli comando connection.autoconnect para habilitar o deshabilitar automáticamente la conexión en el arranque del sistema.

[root@host ~]# nmcli con mod static-ens3 ipv4.addresses 192.0.2.2/24 \
ipv4.gateway 192.0.2.254 connection.autoconnect yes
Use el siguiente comando para actualizar la conexión static-ens3 para establecer la dirección IPv6 2001:db8:0:1::a00:1/64 y la puerta de enlace predeterminada 2001:db8:0:1::1.

[root@host ~]# nmcli con mod static-ens3 ipv6.addresses 2001:db8:0:1::a00:1/64 \
ipv6.gateway 2001:db8:0:1::1
Importante
Para cambiar la configuración de una conexión DHCP para que sea estática, actualice la configuración de ipv4.method de auto o dhcp a manual. Para una conexión IPv6, actualice la configuración ipv6.method. Si el método no se configura correctamente, la conexión puede bloquearse o estar incompleta cuando se activa, o puede obtener una dirección de DHCP o SLAAC además de la dirección estática configurada.

Algunas configuraciones pueden tener varios valores. Es posible agregar un valor específico a la lista o eliminarlo de la configuración de la conexión al agregar un símbolo más (+) o un símbolo menos (-) al comienzo del nombre de la configuración. Si no se incluye un signo más o menos, el valor especificado reemplaza la lista actual de la configuración. El siguiente ejemplo agrega el servidor DNS 2.2.2.2 a la conexión static-ens3.

[root@host ~]# nmcli con mod static-ens3 +ipv4.dns 2.2.2.2
También puede modificar los perfiles de red editando el archivo de configuración de la conexión en /etc/NetworkManager/system-connections/. Mientras que los comandos nmcli se comunican directamente con NetworkManager para implementar modificaciones inmediatamente, las ediciones del archivo de conexión no se implementan hasta que se solicita a NetworkManager que vuelva a cargar el archivo de configuración. Con la edición manual, puede crear configuraciones complejas en pasos y, luego, cargar la configuración final cuando esté lista. El siguiente ejemplo carga todos los perfiles de conexión.

[root@host ~]# nmcli con reload
El siguiente ejemplo carga solo el perfil de conexión eno2 en /etc/NetworkManager/system-connections/eno2.nmconnection.

[root@host ~]# nmcli con reload eno2
Eliminación de una conexión de red
El comando nmcli connection delete elimina una conexión del sistema. Este comando desconecta el dispositivo y elimina el archivo de configuración de la conexión.

[root@host ~]# nmcli con del static-ens3
Permisos para modificar la configuración de NetworkManager
El usuario root puede usar el comando nmcli para revisar la configuración de la red.

Los usuarios sin privilegios que han iniciado sesión en la consola física o virtual también pueden realizar la mayoría de los cambios de configuración de red. Si hay una persona en la consola del sistema, es probable que el sistema se esté usando como una estación de trabajo o una computadora portátil donde el usuario necesita configurar, activar y desactivar las conexiones. Los usuarios sin privilegios que inician sesión con ssh deben cambiar al usuario root para cambiar la configuración de red.

Use el comando nmcli general permissions para ver sus permisos actuales. El siguiente ejemplo enumera los permisos de NetworkManager del usuario root.

[root@host ~]# nmcli gen permissions
PERMISSION                                                        VALUE
org.freedesktop.NetworkManager.checkpoint-rollback                yes
org.freedesktop.NetworkManager.enable-disable-connectivity-check  yes
org.freedesktop.NetworkManager.enable-disable-network             yes
org.freedesktop.NetworkManager.enable-disable-statistics          yes
org.freedesktop.NetworkManager.enable-disable-wifi                yes
org.freedesktop.NetworkManager.enable-disable-wimax               yes
org.freedesktop.NetworkManager.enable-disable-wwan                yes
org.freedesktop.NetworkManager.network-control                    yes
org.freedesktop.NetworkManager.reload                             yes
org.freedesktop.NetworkManager.settings.modify.global-dns         yes
org.freedesktop.NetworkManager.settings.modify.hostname           yes
org.freedesktop.NetworkManager.settings.modify.own                yes
org.freedesktop.NetworkManager.settings.modify.system             yes
org.freedesktop.NetworkManager.sleep-wake                         yes
org.freedesktop.NetworkManager.wifi.scan                          yes
org.freedesktop.NetworkManager.wifi.share.open                    yes
org.freedesktop.NetworkManager.wifi.share.protected               yes
El siguiente ejemplo enumera los permisos de NetworkManager del usuario.

[user@host ~]$ nmcli gen permissions
PERMISSION                                                        VALUE
org.freedesktop.NetworkManager.checkpoint-rollback                auth
org.freedesktop.NetworkManager.enable-disable-connectivity-check  no
org.freedesktop.NetworkManager.enable-disable-network             no
org.freedesktop.NetworkManager.enable-disable-statistics          no
org.freedesktop.NetworkManager.enable-disable-wifi                no
org.freedesktop.NetworkManager.enable-disable-wimax               no
org.freedesktop.NetworkManager.enable-disable-wwan                no
org.freedesktop.NetworkManager.network-control                    auth
org.freedesktop.NetworkManager.reload                             auth
org.freedesktop.NetworkManager.settings.modify.global-dns         auth
org.freedesktop.NetworkManager.settings.modify.hostname           auth
org.freedesktop.NetworkManager.settings.modify.own                auth
org.freedesktop.NetworkManager.settings.modify.system             auth
org.freedesktop.NetworkManager.sleep-wake                         no
org.freedesktop.NetworkManager.wifi.scan                          auth
org.freedesktop.NetworkManager.wifi.share.open                    no
org.freedesktop.NetworkManager.wifi.share.protected               no
Comandos útiles de NetworkManager
En la siguiente tabla, se enumeran los comandos nmcli clave abordados en esta sección:

Comando	Propósito
nmcli dev status	Muestra el estado de todas las interfaces de red arrojado por NetworkManager.
nmcli con show	Enumerar todas las conexiones.
nmcli con show name	Enumera la configuración actual del nombre de la conexión.
nmcli con add con-name name	Agrega y asigna un nombre a un nuevo perfil de conexión.
nmcli con mod name	Modifica el nombre de la conexión.
nmcli con reload	Vuelva a cargar los archivos de configuración, después de la edición manual de archivos.
nmcli con up name	Active el nombre de la conexión.
nmcli dev dis dev	Desconecte la interfaz, que también desactiva la conexión actual.
nmcli con del name	Elimine la conexión especificada y su archivo de configuración.