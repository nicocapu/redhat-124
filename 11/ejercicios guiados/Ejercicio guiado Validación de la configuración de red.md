Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start net-validate
Instrucciones

Use el comando ssh para iniciar sesión en servera con el usuario student. Los sistemas están configurados para usar claves SSH para la autenticación y acceso sin contraseña para servera.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$
Localice el nombre de la interfaz de red asociado con la dirección Ethernet 52:54:00:00:fa:0a. Registre o recuerde este nombre y utilícelo para reemplazar el marcador de posición enX en los comandos subsiguientes.

Importante
Los nombres de la interfaz de red están determinados por su tipo de bus y el orden de detección de los dispositivos durante el arranque. Los nombres de la interfaz de red varían según la plataforma del curso y el hardware en uso.

En su sistema, localice el nombre de la interfaz (como ens06 o en1p2) asociado a la dirección Ethernet 52:54:00:00:fa:0a. Use este nombre de interfaz para reemplazar el marcador de posición enX que se usa a lo largo de este ejercicio.

[student@servera ~]$ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enX: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 52:54:00:00:fa:0a brd ff:ff:ff:ff:ff:ff
Visualice la dirección IP y la máscara de red actuales de todas las interfaces.

[student@servera ~]$ ip -br addr
lo          UP          127.0.0.1/8 ::1/128
enX:        UP          172.25.250.10/24 fe80::3059:5462:198:58b2/64
Visualice las estadísticas correspondientes a la interfaz enX.

[student@servera ~]$ ip -s link show enX
2: enX: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:fa:0a brd ff:ff:ff:ff:ff:ff
    RX: bytes  packets  errors  dropped overrun mcast
    89014225   168251   0       154418  0       0
    TX: bytes  packets  errors  dropped carrier collsns
    608808     6090     0       0       0       0
Visualice la información de enrutamiento.

[student@servera ~]$ ip route
default via 172.25.250.254 dev enX proto static metric 100
172.25.250.0/24 dev enX proto kernel scope link src 172.25.250.10 metric 100
Verifique que se pueda acceder al enrutador.

[student@servera ~]$ ping -c3 172.25.250.254
PING 172.25.250.254 (172.25.250.254) 56(84) bytes of data.
64 bytes from 172.25.250.254: icmp_seq=1 ttl=64 time=0.196 ms
64 bytes from 172.25.250.254: icmp_seq=2 ttl=64 time=0.436 ms
64 bytes from 172.25.250.254: icmp_seq=3 ttl=64 time=0.361 ms

--- 172.25.250.254 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 49ms
rtt min/avg/max/mdev = 0.196/0.331/0.436/0.100 ms
Visualice todos los saltos entre el sistema local y el sistema classroom.example.com.

[student@servera ~]$ tracepath classroom.example.com
 1?: [LOCALHOST]                      pmtu 1500
 1:  bastion.lab.example.com                               0.337ms
 1:  bastion.lab.example.com                               0.122ms
 2:  172.25.254.254                                        0.602ms reached
     Resume: pmtu 1500 hops 2 back 2
Visualice los sockets TCP de escucha en el sistema local.

[student@servera ~]$ ss -lt
State      Recv-Q Send-Q      Local Address:Port         Peer Address:Port
LISTEN     0      128               0.0.0.0:sunrpc            0.0.0.0:*
LISTEN     0      128               0.0.0.0:ssh               0.0.0.0:*
LISTEN     0      128                  [::]:sunrpc               [::]:*
LISTEN     0      128                  [::]:ssh                  [::]:*
Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish net-validate