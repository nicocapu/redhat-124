Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start fs-locate
Instrucciones

En la máquina workstation, use el comando ssh para iniciar sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$
Use el comando locate para buscar archivos en la máquina servera.

Actualice la base de datos locatedb manualmente en la máquina server. Use el comando sudo updatedb para actualizar la base de datos usada.

[student@servera ~]$ sudo updatedb
[sudo] password for student: student
[student@servera ~]$
Busque el archivo de configuración logrotate.conf.

[student@servera ~]$ locate logrotate.conf
/etc/logrotate.conf
/usr/share/man/man5/logrotate.conf.5.gz
Busque el archivo de configuración networkmanager.conf e ignore la distinción entre mayúsculas y minúsculas.

[student@servera ~]$ locate -i networkmanager.conf
/etc/NetworkManager/NetworkManager.conf
/etc/dbus-1/system.d/org.freedesktop.NetworkManager.conf
/usr/share/man/man5/NetworkManager.conf.5.gz
Use el comando find a fin de realizar búsquedas en tiempo real en la máquina servera de acuerdo con los siguientes requisitos:

Enumere todos los archivos en el directorio /var/lib que sean propietario del usuario chrony.

Enumere todos los archivos en el directorio /var que sean propietario del usuario root y del grupo mail.

Enumere todos los archivos en el directorio /usr/bin que tengan un tamaño superior a 50 KB.

Enumere todos los archivos en el directorio /home/student que se hayan modificado en los últimos 120 minutos.

Enumere todos los archivos del dispositivo de bloque en el directorio /dev.

Busque todos los archivos en el directorio /var/lib que es propietario del usuario chrony, con privilegio root.

[student@servera ~]$ sudo find /var/lib -user chrony
[sudo] password for student: student
/var/lib/chrony
/var/lib/chrony/drift
Enumere todos los archivos en el directorio /var que sean propietario del usuario root y del grupo mail.

[student@servera ~]$ sudo find /var -user root -group mail
/var/spool/mail
Enumere todos los archivos en el directorio /usr/bin que tengan un tamaño superior a 50 KB.

[student@servera ~]$ find /usr/bin -size +50k
/usr/bin/iconv
/usr/bin/locale
/usr/bin/localedef
/usr/bin/cmp
...output omitted...
Enumere todos los archivos en el directorio /home/student que se hayan modificado en los últimos 120 minutos.

[student@servera ~]$ find /home/student -mmin -120
/home/student/.bash_logout
/home/student/.bash_profile
/home/student/.bashrc
...output omitted...
Enumere todos los archivos del dispositivo de bloque en el directorio /dev.

[student@servera ~]$ find /dev -type b
/dev/vdd
/dev/vdc
/dev/vdb
/dev/vda3
/dev/vda2
/dev/vda1
/dev/vda
Nota
Los nombres de los dispositivos de bloque pueden variar en diferentes sistemas.

Regrese a la máquina workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish fs-locate