Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start net-configure
Instrucciones

Use el comando ssh para iniciar sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Visualización de la información de interfaz de red

Importante
Los nombres de la interfaz de red están determinados por su tipo de bus y el orden de detección de los dispositivos durante el arranque. Los nombres de la interfaz de red variarán según la plataforma del curso y el hardware en uso.

En su sistema, localice el nombre de la interfaz (como eth1, ens06 o enp0p2) asociado a la dirección Ethernet 52:54:00:00:fa:0a. Use este nombre de interfaz para reemplazar el marcador de posición eth0 que se usa a lo largo de este ejercicio, en caso de ser diferente.

Localice el nombre de la interfaz de red asociado con la dirección Ethernet 52:54:00:00:fa:0a. Registre o recuerde este nombre y utilícelo para reemplazar el marcador de posición eth0 en los comandos subsiguientes.

[root@servera ~]# ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:fa:0a brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    altname ens3
...output omitted...
Use el comando nmcli para ver la configuración de red.

Use el comando nmcli con show --active para mostrar solo las conexiones activas.

Su nombre de interfaz de red debe aparecer debajo de la columna DEVICE de los resultados, y el nombre de la conexión activa para ese dispositivo aparece en la misma línea debajo de la columna NAME. Este ejercicio asume que la conexión activa es System eth0. Si el nombre de la conexión activa es diferente, use ese nombre en lugar de System eth0 para el resto de este ejercicio.

[root@servera ~]# nmcli con show --active
NAME         UUID                                  TYPE      DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  ethernet  eth0
...output omitted...
Muestre todos los parámetros de configuración para la conexión activa.

[root@servera ~]# nmcli con show "System eth0"
connection.id:                          System eth0
connection.uuid:                        5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03
connection.stable-id:                   --
connection.type:                        802-3-ethernet
connection.interface-name:              eth0
connection.autoconnect:                 yes
...output omitted...
ipv4.method:                            manual
ipv4.dns:                               172.25.250.220
ipv4.dns-search:                        lab.example.com,example.com
ipv4.dns-options:                       --
ipv4.dns-priority:                      0
ipv4.addresses:                         172.25.250.10/24
ipv4.gateway:                           172.25.250.254
...output omitted...
GENERAL.NAME:                           System eth0
GENERAL.UUID:                           5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03
GENERAL.DEVICES:                        eth0
GENERAL.IP-IFACE:                       eth0
GENERAL.STATE:                          activated
GENERAL.DEFAULT:                        yes
...output omitted...
Muestre el estado del dispositivo.

[root@servera ~]# nmcli dev status
DEVICE  TYPE      STATE                   CONNECTION
eth0    ethernet  connected               System eth0
eth1    ethernet  connected               System eth1
lo      loopback  connected (externally)  lo
Muestre los parámetros de configuración para el dispositivo eth0.

[root@servera ~]# nmcli dev show eth0
GENERAL.DEVICE:                         eth0
GENERAL.TYPE:                           ethernet
GENERAL.HWADDR:                         52:54:00:00:FA:0A
GENERAL.MTU:                            1500
GENERAL.STATE:                          100 (connected)
GENERAL.CONNECTION:                     System eth0
GENERAL.CON-PATH:                       /org/freedesktop/NetworkManager/ActiveConnection/2
WIRED-PROPERTIES.CARRIER:               on
IP4.ADDRESS[1]:                         172.25.250.10/24
IP4.GATEWAY:                            172.25.250.254
IP4.ROUTE[1]:                           dst = 172.25.250.0/24, nh = 0.0.0.0, mt = 100
IP4.ROUTE[2]:                           dst = 0.0.0.0/0, nh = 172.25.250.254, mt = 100
IP4.DNS[1]:                             172.25.250.220
IP4.SEARCHES[1]:                        lab.example.com
IP4.SEARCHES[2]:                        example.com
IP6.ADDRESS[1]:                         fe80::5054:ff:fe00:fa0a/64
IP6.GATEWAY:                            --
IP6.ROUTE[1]:                           dst = fe80::/64, nh = ::, mt = 256
Cree una conexión estática con la misma dirección IPv4, prefijo de red y puerta de enlace predeterminada que la conexión activa. Asigne el nombre static-addr a la conexión nueva.

Aviso
Dado que el acceso al equipo se logra a través de la conexión de red principal, configurar los valores incorrectos durante la configuración de red puede hacer que su equipo no pueda encontrarse. Si no puede encontrar su máquina, use el botón Reset que está arriba de lo que antes era la pantalla gráfica del equipo e inténtelo de nuevo.

[root@servera ~]# nmcli con add con-name static-addr \
ifname eth0 type ethernet ipv4.method manual ipv4.dns 172.25.250.220 \
ipv4.addresses 172.25.250.10/24 ipv4.gateway 172.25.250.254
Connection 'static-addr' (3ef7c2c6-8c72-4cb6-9b19-2878e50285b1) successfully added.
Muestre y active la conexión nueva.

Visualice todas las conexiones.

[root@servera ~]# nmcli con show
NAME         UUID                                  TYPE      DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  ethernet  eth0
System eth1  9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04  ethernet  eth1
lo           d22fdd46-f935-4212-8908-7cdd37b9f723  loopback  lo
static-addr  3ef7c2c6-8c72-4cb6-9b19-2878e50285b1  ethernet  --
Visualice las conexiones activas.

[root@servera ~]# nmcli con show --active
NAME         UUID                                  TYPE      DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  ethernet  eth0
System eth1  9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04  ethernet  eth1
lo           d22fdd46-f935-4212-8908-7cdd37b9f723  loopback  lo
Active la nueva conexión static-addr.

[root@servera ~]# nmcli con up static-addr
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/4)
Verifique la nueva conexión activa.

[root@servera ~]# nmcli con show --active
NAME         UUID                                  TYPE      DEVICE
static-addr  3ef7c2c6-8c72-4cb6-9b19-2878e50285b1  ethernet  eth0
System eth1  9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04  ethernet  eth1
lo           d22fdd46-f935-4212-8908-7cdd37b9f723  loopback  lo
Actualice la conexión anterior para que no se inicie en el arranque. Verifique que se use la conexión static-addr cuando se reinicie el sistema.

Deshabilite la conexión original para que no se inicie automáticamente en el arranque.

[root@servera ~]# nmcli con mod "System eth0" \
connection.autoconnect no
Reinicie el sistema.

[root@servera ~]# systemctl reboot
Connection to servera closed by remote host.
Connection to servera closed.
[student@workstation ~]$
Inicie sesión en la máquina servera y verifique que la conexión static-addr sea la conexión activa.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ nmcli con show --active
NAME         UUID                                  TYPE      DEVICE
static-addr  3ef7c2c6-8c72-4cb6-9b19-2878e50285b1  ethernet  eth0
System eth1  9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04  ethernet  eth1
lo           6e328ad2-7ea6-411a-a0e8-b7658c71b4d7  loopback  lo
Pruebe la conectividad con las direcciones de red nuevas.

Verifique la dirección IP.

[student@servera ~]$ ip -br addr show eth0
eth0             UP             172.25.250.10/24 fe80::1be9:a14f:c8d9:8af8/64
Verifique la puerta de enlace predeterminada.

[student@servera ~]$ ip route
default via 172.25.250.254 dev eth0 proto static metric 100
10.80.0.0/16 dev eth1 proto kernel scope link src 10.80.3.1 metric 101
169.254.169.254 via 10.80.0.10 dev eth1 proto dhcp src 10.80.3.1 metric 101
172.25.250.0/24 dev eth0 proto kernel scope link src 172.25.250.10 metric 100
Compruebe la dirección DNS.

[student@servera ~]$ ping -c3 172.25.250.220
PING 172.25.250.220 (172.25.250.220) 56(84) bytes of data.
64 bytes from 172.25.250.220: icmp_seq=1 ttl=64 time=0.999 ms
64 bytes from 172.25.250.220: icmp_seq=2 ttl=64 time=0.250 ms
64 bytes from 172.25.250.220: icmp_seq=3 ttl=64 time=0.293 ms

--- 172.25.250.220 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 0.250/0.514/0.999/0.343 ms
Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish net-configure