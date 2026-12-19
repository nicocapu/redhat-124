Este comando garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start net-hostnames
Instrucciones

Inicie sesión en servera con el usuario student y cambie al usuario root.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@testa ~]$ sudo -i
[sudo] password for student: student
[root@testa ~]#
Visualice la configuración del nombre del host actual.

Muestre el nombre del host actual.

[root@testa ~]# hostname
testa
Muestre el estado del nombre del host. El nombre de host persistente configurado localmente se muestra en el campo Static hostname. El nombre de host de tiempo de ejecución actual, que se obtiene de los servicios de red DHCP o DNS, se muestra en el campo Transient hostname.

[root@testa ~]# hostnamectl status
   Static hostname: servera.lab.example.com
Transient hostname: testa
         Icon name: computer-vm
           Chassis: vm 🖴
        Machine ID: ace63d6701c2489ab9c0960c0f1afe1d
           Boot ID: 03bf1d5518bd43b4a25cfe9a18d5a46a
    Virtualization: kvm
  Operating System: Red Hat Enterprise Linux 9.0 (Plow)
       CPE OS Name: cpe:/o:redhat:enterprise_linux:9::baseos
            Kernel: Linux 5.14.0-70.13.1.el9_0.x86_64
      Architecture: x86-64
   Hardware Vendor: Red Hat
    Hardware Model: OpenStack Compute
Configure un nombre de host estático para que coincida con el nombre del host estático actual.

Cambie el nombre de host y el archivo de configuración del nombre de host.

[root@testa ~]# hostnamectl hostname \
servera.lab.example.com
Visualice el contenido del archivo /etc/hostname que proporciona el nombre del host al inicio de la red.

[root@testa ~]# cat /etc/hostname
servera.lab.example.com
Cierre la sesión y vuelva a iniciarla en servera con el usuario student. Cambie al usuario root para cambiar el símbolo del sistema a fin de mostrar el nombre de host actualizado.

[root@testa ~]# exit
logout
[student@testa ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Muestre el estado del nombre del host. El nombre de host temporal no se muestra ahora que se configuró un nombre de host estático.

[root@servera ~]# hostnamectl status
 Static hostname: servera.lab.example.com
       Icon name: computer-vm
         Chassis: vm
      Machine ID: 63b272eae8d5443ca7aaa5593479b25f
         Boot ID: ef299e0e957041ee81d0617fc98ce5ef
  Virtualization: kvm
Operating System: Red Hat Enterprise Linux 9.0 (Plow)
     CPE OS Name: cpe:/o:redhat:enterprise_linux:9::baseos
          Kernel: Linux 5.14.0-70.el9.x86_64
    Architecture: x86-64
 Hardware Vendor: Red Hat
  Hardware Model: OpenStack Compute
Cambie temporalmente el nombre del host a testname.

Cambie el nombre de host.

[root@servera ~]# hostname testname
Muestre el nombre del host actual.

[root@servera ~]# hostname
testname
Visualice el contenido del archivo /etc/hostname que proporciona el nombre del host al inicio de la red.

[root@servera ~]# cat /etc/hostname
servera.lab.example.com
Reinicie el sistema.

[root@servera ~]# systemctl reboot
Connection to servera closed by remote host.
Connection to servera closed.
[student@workstation ~]$
Inicie sesión en servera con el usuario student y cambie al usuario root.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Muestre el nombre del host actual.

[root@servera ~]# hostname
servera.lab.example.com
Agregue class como apodo local para el servidor del aula y asegúrese de poder hacer ping al servidor con ese apodo.

Busque la dirección IP del servidor classroom.example.com.

[root@servera ~]# host classroom.example.com
classroom.example.com has address 172.25.254.254
Actualice el archivo /etc/hosts para agregar el servidor class para acceder a la dirección IP 172.25.254.254. En el siguiente ejemplo, se muestra el contenido esperado del archivo /etc/hosts.

[root@servera ~]# vim /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
172.25.254.254 classroom.example.com classroom class
Busque la dirección IP del servidor class.

[root@servera ~]# host class
Host class not found: 3(NXDOMAIN)
[root@servera ~]# getent hosts class
172.25.254.254  classroom.example.com classroom class
Use el comando ping para enviar paquetes al servidor class.

[root@servera ~]# ping -c3 class
PING classroom.example.com (172.25.254.254) 56(84) bytes of data.
64 bytes from classroom.example.com (172.25.254.254): icmp_seq=1 ttl=63 time=1.21 ms
64 bytes from classroom.example.com (172.25.254.254): icmp_seq=2 ttl=63 time=0.688 ms
64 bytes from classroom.example.com (172.25.254.254): icmp_seq=3 ttl=63 time=0.559 ms

--- classroom.example.com ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2046ms
rtt min/avg/max/mdev = 0.559/0.820/1.214/0.283 ms
Regrese al sistema workstation con el usuario student.

[root@servera ~]# exit
logout
[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish net-hostnames