Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start net-edit
Instrucciones

En la máquina workstation, use el comando ssh para iniciar sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$
Localice nombres de interfaz de red con el comando ip link.

Importante
Los nombres de la interfaz de red están determinados por su tipo de bus y el orden de detección de los dispositivos durante el arranque. Los nombres de la interfaz de red variarán según la plataforma del curso y el hardware en uso.

Localice el nombre de la interfaz de red asociado con la dirección Ethernet en su sistema. Registre o recuerde este nombre y utilícelo para reemplazar el marcador de posición en_X_ en los comandos subsiguientes. La conexión activa se denomina System eth0 y la configuración se encuentra en el archivo /etc/NetworkManager/system-connections/"System eth0.nmconnection".

[student@servera ~]$ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:fa:0a brd ff:ff:ff:ff:ff:ff
    altname enp0s3
    altname ens3
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 8942 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether fa:16:3e:15:d4:0d brd ff:ff:ff:ff:ff:ff
    altname enp0s4
    altname ens4
[student@servera ~]$ nmcli con show --active
NAME         UUID                                  TYPE      DEVICE
System eth0  5fb06bd0-0bb0-7ffb-45f1-d6edd65f3e03  ethernet  eth0
System eth1  9c92fad9-6ecb-3e6c-eb4d-8a47c6f50c04  ethernet  eth1
lo           0e77d074-dd20-465e-87f5-e3974e6f42ab  loopback  lo
[student@servera ~]$ ls /etc/NetworkManager/system-connections/
'System eth0.nmconnection'
En la máquina servera, cambie al usuario root y luego edite el archivo /etc/NetworkManager/system-connections/"System eth0.nmconnection" para agregar la dirección 10.0.1.1/24.

Use el comando sudo -i para cambiar al usuario root.

[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Edite el archivo de configuración /etc/NetworkManager/system-connections/"System eth0.nmconnection". Agregue la dirección 10.0.1.1/24 como la segunda dirección debajo de la primera dirección en el archivo.

...output omitted...
[ipv4]
address1=172.25.250.10/24,172.25.250.254
address2=10.0.1.1/24
...output omitted...
Active la nueva dirección de red con el comando nmcli.

Vuelva a cargar los cambios en la configuración para que NetworkManager los lea.

[root@servera ~]# nmcli con reload
Active la conexión con los cambios.

[root@servera ~]# nmcli con up "System eth0"
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/4)
Verifique que la nueva dirección IP se haya asignado correctamente.

[root@servera ~]# ip -br addr show eth0
eth0             UP             172.25.250.10/24 10.0.1.1/24 fe80::5054:ff:fe00:fa0a/64
Regrese a la máquina workstation con el usuario student.

[root@servera ~]# exit
logout
[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
En la máquina serverb, edite el archivo /etc/NetworkManager/system-connections/"System eth0.nmconnection" para agregar una dirección 10.0.1.2/24 y, luego, cargue la nueva configuración.

Inicie sesión en la máquina serverb con el usuario student y cambie al usuario root.

[student@workstation ~]$ ssh student@serverb
...output omitted...
[student@serverb ~]$ sudo -i
[sudo] password for student: student
[root@serverb ~]#
Edite el archivo de configuración /etc/NetworkManager/system-connections/"System eth0.nmconnection". Agregue la dirección 10.0.1.2/24 como la segunda dirección debajo de la primera dirección en el archivo.

...output omitted...
[ipv4]
address1=172.25.250.11/24,172.25.250.254
address2=10.0.1.2/24
...output omitted...
Vuelva a cargar los cambios en la configuración para que NetworkManager los lea.

[root@serverb ~]# nmcli con reload
Active la conexión con los cambios.

[root@serverb ~]# nmcli con up "System eth0"
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/4)
Verifique que la nueva dirección IP se haya asignado correctamente.

[root@serverb ~]# ip -br addr show eth0
eth0             UP             172.25.250.11/24 10.0.1.2/24 fe80::5054:ff:fe00:fa0b/64
Pruebe la conectividad entre las máquinas servera y serverb con las direcciones de red nuevas.

Desde la máquina serverb, haga ping a la nueva dirección de la máquina servera.

[root@serverb ~]# ping -c3 10.0.1.1
PING 10.0.1.1 (10.0.1.1) 56(84) bytes of data.
64 bytes from 10.0.1.1: icmp_seq=1 ttl=64 time=1.23 ms
64 bytes from 10.0.1.1: icmp_seq=2 ttl=64 time=0.372 ms
64 bytes from 10.0.1.1: icmp_seq=3 ttl=64 time=0.440 ms

--- 10.0.1.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2040ms
rtt min/avg/max/mdev = 0.372/0.679/1.225/0.387 ms
Regrese a la máquina workstation con el usuario student.

[root@serverb ~]# exit
logout
[student@serverb ~]$ exit
logout
Connection to serverb closed.
[student@workstation ~]$
Desde la máquina servera, con el usuario student, haga ping a la nueva dirección de la máquina serverb.

[student@workstation ~]$ ssh student@servera ping -c3 10.0.1.2
PING 10.0.1.2 (10.0.1.2) 56(84) bytes of data.
64 bytes from 10.0.1.2: icmp_seq=1 ttl=64 time=0.726 ms
64 bytes from 10.0.1.2: icmp_seq=2 ttl=64 time=0.349 ms
64 bytes from 10.0.1.2: icmp_seq=3 ttl=64 time=0.342 ms

--- 10.0.1.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2087ms
rtt min/avg/max/mdev = 0.342/0.472/0.726/0.179 ms
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish net-edit