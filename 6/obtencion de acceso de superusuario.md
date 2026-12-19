su: permite a los usuarios cambiar a una cuenta de usuario diferente, si se usa desde el usuario regular ademas de incluir la cuenta de usuario como parametro tambien se debe incluir la contraseña de esta

ejemplo:
[user01@host ~]$ su - user02
Password: user02_password
[user02@host ~]$

si se omite el nombre del usuario el comando intenta cambiar a root de forma predeterminada

ejemplo:
[user01@host ~]$ su -
Password: root_password
[root@host ~]#

* su: inicia una shell sin inicio de sesion
* su -(opcion): inicia una shell con inicio de sesion

sudo: requiere su propia contraseña para la autoenticacion, no la del usuario al que quieren acceder, puede permitir que usuarios especificos ejecutencualquier comando o asignarle solo algunos comandos a ese usuario esto se logra con el comando usermod

ejemplo:[user01@host ~]$ sudo usermod -L user02
[sudo] password for user01: user01_password
[user01@host ~]$ su - user02
Password: user02_password
su: Authentication failure
[user01@host ~]$

Si un usuario intenta ejecutar un comando como otro usuario, y la configuracion de sudo no lo permite, el bash bloquea el comando, se registra el intento y, de forma predeterminada, se enviara un correo electronico al usuario root

ejemplo: 
[user02@host ~]$ sudo tail /var/log/secure
[sudo] password for user02: user02_password
user02 is not in the sudoers file.  This incident will be reported.
[user02@host ~]$

Otro beneficio de sudo es registrar de manera predeterminada todos los comandos ejecutados en /var/log/secure.

[user01@host ~]$ sudo tail /var/log/secure
...output omitted...
Mar  9 20:45:46 host sudo[2577]:  user01 : TTY=pts/0 ; PWD=/home/user01 ; USER=root ; COMMAND=/sbin/usermod -L user02
...output omitted...

sudo -i: se utiliza para acceder a la cuenta root con sudo
sudo -s: se ejecuta la shell sin los scripts interactivos

ejemplo: 
[ec2-user@host ~]$ sudo -i
[sudo] password for ec2-user: ec2-user_password
[root@host ~]#

el archivo /etc/sudoers es el archivo de configuracion principal del comando sudo para editarlo se usa el comando especial visudo

ejemplo:
%wheel        ALL=(ALL:ALL)       ALL
* %wheel es el usuario o grupo al que se le aplica la regla
* ALL = (ALL:ALL): especifica que en cualquier host con este archivo (el primer ALL), los usuarios en el grupo wheel pueden ejecutar comandos como cualquier otro usuario (el segundo ALL) y cualquier otro grupo (el tercero ALL) en el sistema.
* ALL: especifica que los usuarios en el grupo wheel pueden ejectar cualquier comando

Para habilitar el acceso sudo completo para el usuario user01, puede crear el archivo /etc/sudoers.d/user01 con el siguiente contenido:

user01        ALL=(ALL)       ALL

Para habilitar el acceso sudo completo para el grupo group01, puede crear el archivo /etc/sudoers.d/group01 con el siguiente contenido:

%group01        ALL=(ALL)       ALL

Para permtir que los usuarios en el grupo games ejecuten el comando id con el usuario operator, puede crear el archivo /etc/sudoers.d/games con el siguiente contenido:

%games ALL=(operator) /bin/id

Tambien es posible configurar sudo para permitir que un usuario ejecute comandos como otro usuario sin ingresar su contraseña, con el comando NOPASSWD: ALL:

ansible        ALL=(ALL)       NOPASSWD: ALL
