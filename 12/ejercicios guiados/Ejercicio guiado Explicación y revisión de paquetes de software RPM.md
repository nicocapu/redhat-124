Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start software-rpm
Instrucciones

Use el comando ssh para iniciar sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$
Ver información del paquete y enumerar archivos en el paquete rhcsa-script-1.0.0-1.noarch.rpm. También vea el script que se ejecuta cuando se instala o desinstala el paquete.

Vea información para el paquete rhcsa-script-1.0.0-1.noarch.rpm.

[student@servera ~]$ rpm -q -p rhcsa-script-1.0.0-1.noarch.rpm -i
Name        : rhcsa-script
Version     : 1.0.0
Release     : 1
Architecture: noarch
Install Date: (not installed)
Group       : System
Size        : 593
License     : GPL
Signature   : (none)
Source RPM  : rhcsa-script-1.0.0-1.src.rpm
Build Date  : Wed 23 Mar 2022 08:24:21 AM EDT
Build Host  : localhost
Packager    : Bernardo Gargallo
URL         : http://example.com
Summary     : RHCSA Practice Script
Description :
A RHCSA practice script.
The package changes the motd.
Nota
El paquete anterior modifica el MOTD o "Mensaje del día". Un sistema muestra el MOTD a los usuarios cuando inician sesión en los sistemas.

Enumere archivos en el paquete rhcsa-script-1.0.0-1.noarch.rpm.

[student@servera ~]$ rpm -q -p rhcsa-script-1.0.0-1.noarch.rpm -l
/opt/rhcsa-script/mymotd
También vea el script que se ejecuta cuando se instala o desinstala el paquete rhcsa-script-1.0.0-1.noarch.rpm.

[student@servera ~]$ rpm -q -p rhcsa-script-1.0.0-1.noarch.rpm --scripts
preinstall scriptlet (using /bin/sh):
if [ "$1" == "2" ]; then
   if [ -e /etc/motd.orig ]; then
     mv -f /etc/motd.orig /etc/motd
   fi
fi
postinstall scriptlet (using /bin/sh):
...output omitted...
Extraiga los contenidos del paquete rhcsa-script-1.0.0-1.noarch.rpm en el directorio /home/student.

Use los comandos rpm2cpio y cpio -tv para enumerar los archivos en el paquete rhcsa-script-1.0.0-1.noarch.rpm.

[student@servera ~]$ rpm2cpio rhcsa-script-1.0.0-1.noarch.rpm | cpio -tv
-rw-r--r--   1 root     root          593 Mar 23 08:24 ./opt/rhcsa-script/mymotd
2 blocks
Extraiga todos los archivos del paquete rhcsa-script-1.0.0-1.noarch.rpm en el directorio /﻿home/student. Use los comandos rpm2cpio y cpio -idv para extraer los archivos y crear los directorios principales cuando sea necesario en modo detallado.

[student@servera ~]$ rpm2cpio rhcsa-script-1.0.0-1.noarch.rpm | cpio -idv
./opt/rhcsa-script/mymotd
2 blocks
Enumere los archivos en el directorio /home/student/opt para verificar que los archivos extraídos sean los mismos que los archivos dentro del paquete.

[student@servera ~]$ ls -lR opt
opt:
total 0
drwxr-xr-x. 2 student student 20 Mar 23 09:22 rhcsa-script

opt/rhcsa-script:
total 4
-rw-r--r--. 1 student student 593 Mar 23 09:22 mymotd
Instale el paquete rhcsa-script-1.0.0-1.noarch.rpm. Use el comando sudo para obtener privilegios de superusuario para instalar el paquete.

Use el comando sudo rpm -ivh para instalar el paquete RPM rhcsa-script-1.0.0-1.noarch.rpm.

[student@servera ~]$ sudo rpm -ivh rhcsa-script-1.0.0-1.noarch.rpm
[sudo] password for student: student
Verifying...                          ################################# [100%]
Preparing...                          ################################# [100%]
Updating / installing...
   1:rhcsa-script-1.0.0-1             ################################# [100%]
[student@servera ~]$
Use el comando rpm para verificar que el paquete esté instalado correctamente.

[student@servera ~]$ rpm -q rhcsa-script
rhcsa-script-1.0.0-1.noarch
Salga de la máquina servera y conéctese nuevamente para probar el nuevo mensaje del día.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$ ssh student@servera
______         _   _   _       _     _____         _       _
| ___ \       | | | | | |     | |   |_   _|       (_)     (_)
| |_/ /___  __| | | |_| | __ _| |_    | |_ __ __ _ _ _ __  _ _ __   __ _
|    // _ \/ _` | |  _  |/ _` | __|   | | '__/ _` | | '_ \| | '_ \ / _` |
| |\ \  __/ (_| | | | | | (_| | |_    | | | | (_| | | | | | | | | | (_| |
\_| \_\___|\__,_| \_| |_/\__,_|\__|   \_/_|  \__,_|_|_| |_|_|_| |_|\__, |
                                                                    __/ |
                                                                   |___/


Activate the web console with: systemctl enable --now cockpit.socket

Register this system with Red Hat Insights: insights-client --register
Create an account or view all your systems at https://red.ht/insights-dashboard
Last login: Wed Mar 23 09:21:26 2022 from 172.25.250.9
[student@servera ~]$
Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish software-rpm