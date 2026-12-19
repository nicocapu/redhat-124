Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start ssh-access
Instrucciones

Desde workstation, abra una sesión de SSH en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
[student@servera ~]$

Abra una sesión de SSH en la máquina serverb con el usuario student. Acepte la clave de host. Use la contraseña student cuando se le solicite la contraseña para el usuario student en la máquina serverb.

[student@servera ~]$ ssh student@serverb
The authenticity of host 'serverb (172.25.250.11)' can't be established.
ED25519 key fingerprint is SHA256:h/hEJa/anxp6AP7BmB5azIPVbPNqieh0oKi4KWOTK80.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'serverb' (ED25519) to the list of known hosts.
student@serverb's password: student
...output omitted...
[student@serverb ~]$


El comando ssh registra la clave de host en el archivo /home/student/.ssh/known_hosts en la máquina servera para identificar la máquina serverb. El usuario student inició la conexión SSH desde la máquina servera. Si el archivo /home/student/.ssh/known_hosts no existe, se crea junto con la nueva entrada en él. El comando ssh no se puede ejecutar correctamente si el host remoto tiene otra clave que no es la que está registrada.

Muestre los usuarios que actualmente han iniciado sesión en la máquina serverb. Se indica que el usuario student ha iniciado sesión en el sistema desde el host con una dirección IP 172.25.250.10, que corresponde a la máquina servera en la red del aula.

[student@serverb ~]$ w --from
03:39:04 up 16 min,  1 user,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
student  pts/0    172.25.250.10    20:40    1.00s  0.01s  0.00s w --from

Salga de la shell del usuario student en la máquina serverb.

[student@serverb ~]$ exit
logout
Connection to serverb closed.
[student@servera ~]$


Abra una sesión de SSH en la máquina serverb con el usuario root. Use redhat como contraseña del usuario root. El comando no le pidió que aceptara la clave de host porque esta se encontró entre los hosts conocidos. Si la identidad de la máquina serverb cambia, OpenSSH le solicita que desafíe la nueva clave de host.

[student@servera ~]$ ssh root@serverb
root@serverb's password: redhat
...output omitted...
[root@serverb ~]#

Ejecute el comando w para mostrar los usuarios que actualmente han iniciado sesión en la máquina serverb. El resultado indica que el usuario root ha iniciado sesión en el sistema desde el host con una dirección IP 172.25.250.10, que corresponde a la máquina servera en la red del aula.

[root@serverb ~]# w --from
03:46:05 up 23 min,  1 user,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
root     pts/0    172.25.250.10    20:44    1.00s  0.02s  0.00s w --from

Salga de la shell del usuario root en la máquina serverb.

[root@serverb ~]# exit
logout
Connection to serverb closed.
[student@servera ~]$

Elimine el archivo /home/student/.ssh/known_hosts de la máquina servera. Esta operación hace que ssh pierda las identidades registradas de los sistemas remotos.

[student@servera ~]$ rm /home/student/.ssh/known_hosts

Las claves de host pueden cambiar por razones legítimas: quizás la máquina remota se reinstaló o se reemplazó debido a una falla del hardware. Por lo general, es aconsejable eliminar la entrada de clave solo para el host particular en el archivo known_hosts. Dado que este archivo particular known_hosts tiene solo una entrada, puede eliminar todo el archivo.

Abra una sesión de SSH en la máquina serverb con el usuario student. Si se le solicita, acepte la clave de host. Use student cuando se le solicite la contraseña para el usuario student en la máquina serverb.

[student@servera ~]$ ssh student@serverb
The authenticity of host 'serverb (172.25.250.11)' can't be established.
ED25519 key fingerprint is SHA256:h/hEJa/anxp6AP7BmB5azIPVbPNqieh0oKi4KWOTK80.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added 'serverb' (ED25519) to the list of known hosts.
student@serverb's password: student
...output omitted...
[student@serverb ~]$

El comando ssh le solicitó que confirmara si deseaba aceptar o rechazar la clave de host porque no pudo encontrar una para el host remoto.

Salga de la shell del usuario student en la máquina serverb y confirme que una instancia nueva de known_hosts existe en la máquina servera.

[student@serverb ~]$ exit
logout
Connection to serverb closed.
[student@servera ~]$ ls -l /home/student/.ssh/known_hosts
-rw-------. 1 student student 819 Mar 24 03:47 /home/student/.ssh/known_hosts

Confirme si la nueva instancia del archivo known_hosts tiene la clave de host de la máquina serverb. La siguiente salida del comando es un ejemplo; su salida de workstation puede diferir .

[student@servera ~]$ cat /home/student/.ssh/known_hosts
...output omitted...
serverb ecdsa-sha2-nistp256 AAAAB3NzaC1yc2EAAAADAQ...
...output omitted...

Ejecute de forma remota el comando hostname en la máquina serverb sin acceder a la shell interactiva.

[student@servera ~]$ ssh student@serverb hostname
student@serverb's password: student
serverb.lab.example.com

Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish ssh-access