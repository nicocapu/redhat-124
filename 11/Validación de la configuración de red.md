Recopilación de la información de interfaz de red
El comando ip link enumera todas las interfaces de red disponibles en su sistema. En el siguiente ejemplo, el servidor tiene tres interfaces de red: lo, que es el dispositivo de bucle invertido que está conectado al propio servidor, y dos interfaces Ethernet, ens3 y ens4.

[user@host ~]$ ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:00:0a brd ff:ff:ff:ff:ff:ff
3: ens4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:00:1e brd ff:ff:ff:ff:ff:ff
Para configurar una interfaz de red correctamente, debe saber qué interfaz está conectada a qué red. A menudo, puede obtener la dirección MAC de la interfaz conectada a cada red, ya sea porque está impresa físicamente en la tarjeta o el servidor, o porque es una máquina virtual y usted sabe cómo está configurada. La dirección MAC del dispositivo aparece después de link/ether para cada interfaz. Así que ya sabes que la tarjeta de red con la dirección MAC 52:54:00:00:00:0a es la interfaz de red ens3.

Visualización de las direcciones IP
Use el comando ip para ver la información del dispositivo y de la dirección. Una sola interfaz de red puede tener varias direcciones IPv4 o IPv6.

[user@host ~]$ ip addr show ens3
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 10001
    link/ether 52:54:00:00:00:0b brd ff:ff:ff:ff:ff:ff2
    inet 192.0.2.2/24 brd 192.0.2.255 scope global ens33
       valid_lft forever preferred_lft forever
    inet6 2001:db8:0:1:5054:ff:fe00:b/64 scope global4
       valid_lft forever preferred_lft forever
    inet6 fe80::5054:ff:fe00:b/64 scope link5
       valid_lft forever preferred_lft forever
1

Una interfaz activa está UP.

2

La cadena link/ether especifica la dirección de hardware (MAC) del dispositivo.

3

La cadena inet muestra una dirección IPv4, la longitud del prefijo de red y el alcance.

4

La cadena inet6 muestra una dirección IPv6, la longitud del prefijo de red y el alcance. Esta dirección es de alcance global y se usa con normalidad.

5

Esta cadena inet6 muestra que la interfaz tiene una dirección IPv6 del alcance de vínculo que solo puede usarse para la comunicación en el vínculo de Ethernet local.

Visualización de estadísticas de rendimiento
El comando ip también puede mostrar estadísticas sobre el rendimiento de la red. Los contadores para cada interfaz de red pueden identificar la presencia de problemas de red. Los contadores registran estadísticas para cosas como la cantidad de paquetes recibidos (RX) y transmitidos (TX), errores de paquetes y paquetes omitidos.

[user@host ~]$ ip -s link show ens3
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
link/ether 52:54:00:00:00:0a brd ff:ff:ff:ff:ff:ff
    RX: bytes  packets  errors  dropped overrun mcast
    269850     2931     0       0       0       0
    TX: bytes  packets  errors  dropped carrier collsns
    300556     3250     0       0       0       0
Verificación de la conectividad entre hosts
El comando ping prueba la conectividad. El comando continúa ejecutándose hasta que se presione Ctrl+c, a menos que se indiquen otras opciones para limitar la cantidad de paquetes enviados.

[user@host ~]$ ping -c3 192.0.2.254
PING 192.0.2.1 (192.0.2.254) 56(84) bytes of data.
64 bytes from 192.0.2.254: icmp_seq=1 ttl=64 time=4.33 ms
64 bytes from 192.0.2.254: icmp_seq=2 ttl=64 time=3.48 ms
64 bytes from 192.0.2.254: icmp_seq=3 ttl=64 time=6.83 ms

--- 192.0.2.254 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 3.485/4.885/6.837/1.424 ms
El comando ping6 es la versión de IPv6 del comando ping en Red Hat Enterprise Linux. La diferencia entre estos comandos es que el comando ping6 se comunica a través de IPv6 y toma direcciones IPv6.

[user@host ~]$ ping6 2001:db8:0:1::1
PING 2001:db8:0:1::1(2001:db8:0:1::1) 56 data bytes
64 bytes from 2001:db8:0:1::1: icmp_seq=1 ttl=64 time=18.4 ms
64 bytes from 2001:db8:0:1::1: icmp_seq=2 ttl=64 time=0.178 ms
64 bytes from 2001:db8:0:1::1: icmp_seq=3 ttl=64 time=0.180 ms
​^C
--- 2001:db8:0:1::1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2001ms
rtt min/avg/max/mdev = 0.178/6.272/18.458/8.616 ms
[user@host ~]$
Cuando hace ping a las direcciones de enlace-local y al grupo multidifusión de todos los nodos de enlace-local (ff02::1), la interfaz de red que se debe usar debe especificarse explícitamente con un identificador de zona de alcance (como ff02::1%ens3). Si se omite esta interfaz de red, se muestra el error de conexión: argumento no válido.

Puede usar el comando ping6 ff02::1 para buscar otros nodos IPv6 en la red local.

[user@host ~]$ ping6 ff02::1%ens4
PING ff02::1%ens4(ff02::1) 56 data bytes
64 bytes from fe80::78cf:7fff:fed2:f97b: icmp_seq=1 ttl=64 time=22.7 ms
64 bytes from fe80::f482:dbff:fe25:6a9f: icmp_seq=1 ttl=64 time=30.1 ms (DUP!)
64 bytes from fe80::78cf:7fff:fed2:f97b: icmp_seq=2 ttl=64 time=0.183 ms
64 bytes from fe80::f482:dbff:fe25:6a9f: icmp_seq=2 ttl=64 time=0.231 ms (DUP!)
​^C
--- ff02::1%ens4 ping statistics ---
2 packets transmitted, 2 received, +2 duplicates, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.183/13.320/30.158/13.374 ms
[user@host ~]$
[user@host ~]$ ping6 -c 1 fe80::f482:dbff:fe25:6a9f%ens4
PING fe80::f482:dbff:fe25:6a9f%ens4(fe80::f482:dbff:fe25:6a9f) 56 data bytes
64 bytes from fe80::f482:dbff:fe25:6a9f: icmp_seq=1 ttl=64 time=22.9 ms

--- fe80::f482:dbff:fe25:6a9f%ens4 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 22.903/22.903/22.903/0.000 ms
Las direcciones de enlace-local de IPv6 pueden ser usadas por otros hosts en el mismo vínculo, al igual que las direcciones normales.

[user@host ~]$ ssh fe80::f482:dbff:fe25:6a9f%ens4
user@fe80::f482:dbff:fe25:6a9f%ens4's password:
Last login: Thu Jun  5 15:20:10 2014 from host.example.com
[user@server ~]$
Solucionar problemas del enrutador
El enrutamiento de la red es complejo y, a veces, el tráfico no se comporta como se espera. Puede usar diferentes herramientas para diagnosticar problemas del enrutador.

Describir la tabla de enrutamiento
Use el comando ip con la opción route para mostrar información de enrutamiento.

[user@host ~]$ ip route
default via 192.0.2.254 dev ens3 proto static metric 1024
192.0.2.0/24 dev ens3 proto kernel scope link src 192.0.2.2
10.0.0.0/8 dev ens4 proto kernel scope link src 10.0.0.11
Todos los paquetes que estén destinados para la red 10.0.0.0/8 se envían directamente al destino mediante el dispositivo ens4. Todos los paquetes que estén destinados para la red 192.0.2.0/24 se envían directamente al destino mediante el dispositivo ens3. Todos los demás paquetes se envían al enrutador predeterminado que está ubicado en 192.0.2.254, y también mediante el dispositivo ens3.

Use el comando ip con la opción -6 para mostrar la tabla de enrutamiento de IPv6.

[user@host ~]$ ip -6 route
unreachable ::/96 dev lo  metric 1024  error -101
unreachable ::ffff:0.0.0.0/96 dev lo  metric 1024  error -101
2001:db8:0:1::/64 dev ens3  proto kernel  metric 256
unreachable 2002:a00::/24 dev lo  metric 1024  error -101
unreachable 2002:7f00::/24 dev lo  metric 1024  error -101
unreachable 2002:a9fe::/32 dev lo  metric 1024  error -101
unreachable 2002:ac10::/28 dev lo  metric 1024  error -101
unreachable 2002:c0a8::/32 dev lo  metric 1024  error -101
unreachable 2002:e000::/19 dev lo  metric 1024  error -101
unreachable 3ffe:ffff::/32 dev lo  metric 1024  error -101
fe80::/64 dev ens3  proto kernel  metric 256
default via 2001:db8:0:1::ffff dev ens3  proto static  metric 1024
La red 2001:db8:0:1::/64 usa la interfaz ens3 (que supuestamente tiene una dirección en esa red).

La red fe80::/64 usa la interfaz ens3 para la dirección de enlace-local. En un sistema con múltiples interfaces, hay una ruta a la red fe80::/64 en cada interfaz para cada dirección de enlace-local.

La ruta predeterminada a todas las redes en Internet IPv6 (la red ::/0) usa el enrutador en la red 2001:db8:0:1::ffff y es accesible con el dispositivo ens3.

Rastreo de rutas de tráfico
Para rastrear la ruta que del tráfico de la red para llegar a un host remoto a través de múltiples enrutadores, use el comando traceroute o tracepath. Estos comandos pueden identificar si hay un problema con uno de sus enrutadores o con uno intermedio. Ambos comandos usan paquetes de UDP para realizar el seguimiento de una ruta de forma predeterminada; sin embargo, muchas redes bloquean el tráfico de UDP e ICMP. El comando traceroute tiene opciones para realizar el seguimiento de la ruta con paquetes UDP (predeterminado), ICMP (-I) o TCP (-T). En general, el comando traceroute no está instalado de forma predeterminada.

[user@host ~]$ tracepath access.redhat.com
...output omitted...
 4:  71-32-28-145.rcmt.qwest.net                          48.853ms asymm  5
 5:  dcp-brdr-04.inet.qwest.net                          100.732ms asymm  7
 6:  206.111.0.153.ptr.us.xo.net                          96.245ms asymm  7
 7:  207.88.14.162.ptr.us.xo.net                          85.270ms asymm  8
 8:  ae1d0.cir1.atlanta6-ga.us.xo.net                     64.160ms asymm  7
 9:  216.156.108.98.ptr.us.xo.net                        108.652ms
10:  bu-ether13.atlngamq46w-bcr00.tbone.rr.com           107.286ms asymm 12
...output omitted...
Cada línea del resultado del comando tracepath representa un enrutador o hop por donde pasa el paquete entre el origen y el destino final. El comando proporciona información adicional para cada hop según esté disponible, que incluye la sincronización en ambos sentidos (RTT) y cualquier cambio en el tamaño de la unidad de transmisión máxima (MTU). La indicación asymm significa que el tráfico llegó a ese enrutador regresó de ese enrutador usando diferentes rutas (asimétricas). Estos enrutadores aquí son para el tráfico saliente, no para el tráfico de retorno.

Los comandos tracepath6 y traceroute -6 son los comandos de IPv6 equivalentes a los comandos tracepath y traceroute.

[user@host ~]$ tracepath6 2001:db8:0:2::451
 1?: [LOCALHOST]                        0.091ms pmtu 1500
 1:  2001:db8:0:1::ba                   0.214ms
 2:  2001:db8:0:1::1                    0.512ms
 3:  2001:db8:0:2::451                  0.559ms reached
     Resume: pmtu 1500 hops 3 back 3
Solución de problemas en puertos y servicios
Los servicios TCP usan sockets como extremos para la comunicación y se componen de una dirección IP, protocolo y número de puerto. En general, los servicios están atentos a los puertos estándares mientras que los clientes usan un puerto disponible en forma aleatoria. Los nombres más conocidos de puertos estándares están enumerados en el archivo /etc/services.

El comando ss se usa para mostrar las estadísticas del socket. El comando ss reemplaza la herramienta anterior netstat, que es parte del paquete net-tools, que algunos administradores de sistemas pueden conocer más, pero que no siempre está instalada.

[user@host ~]$ ss -ta
State      Recv-Q Send-Q      Local Address:Port          Peer Address:Port
LISTEN     0      128                     *:sunrpc                   *:*
LISTEN     0      128                     *:ssh                      *:*1
LISTEN     0      100             127.0.0.1:smtp                      :2
LISTEN     0      128                     *:36889                    *:*
ESTAB      0      0           172.25.250.10:ssh         172.25.254.254:593923
LISTEN     0      128                    [::]:sunrpc                  [::]:*
LISTEN     0      128                    [::]:ssh                     [::]:*4
LISTEN     0      100                   [::1]:smtp                    [::]:*5
LISTEN     0      128                    [::]:34946                   [::]:*
1

*:ssh : el puerto usado para SSH está atento a todas las direcciones IPv4. El carácter de asterisco (*) se usa para indicar todos cuando se hace referencia a los puertos o las direcciones IPv4.

2

127.0.0.1:smtp : el puerto usado para SMTP escucha la interfaz de circuito de retorno de la IPv4 127.0.0.1.

3

172.25.250.10:ssh : la conexión SSH establecida está en la interfaz 172.25.250.10 y se origina de un sistema con una dirección de 172.25.254.254.

4

:::ssh : el puerto usado para SSH está atento a todas las direcciones IPv6. La sintaxis de dos puntos (::) representa todas las interfaces IPv6.

5

::1:smtp : el puerto usado para SMTP escucha la interfaz de circuito de retorno de la ::1 IPv6.

Tabla 11.6. Opciones para ss y netstat

Opción	Descripción
-n	Muestra números en lugar de nombres para las interfaces y los puertos.
-t	Muestra los sockets TCP.
-u	Muestra los sockets UDP.
-l	Muestra solo los sockets a los que está atento.
-a	Muestra todos los sockets (los que escucha y los establecidos).
-p	Muestra el proceso de usar los sockets.
-A inet	Muestra las conexiones activas (pero no los sockets que se escuchan) para la familia de direcciones inet. Es decir, ignora los sockets de dominio UNIX local. Para el comando ss, se muestran las conexiones IPv4 e IPv6. Para el comando netstat, se muestran solo las conexiones IPv4. (El comando netstat -A inet6 mostrará las conexiones IPv6 y el comando netstat -46 mostrará IPv4 e IPv6 al mismo tiempo).