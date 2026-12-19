# Descripción de Secure Shell

El paquete OpenSSH proporciona el protocolo Secure Shell o SSH en Red Hat Enterprise Linux. Con el protocolo SSH, los sistemas pueden comunicarse de forma cifrada y segura a través de una red insegura.

Use el comando ssh para crear una conexión segura a un sistema remoto, autenticarse como un usuario específico y obtener una sesión de shell interactiva en el sistema remoto. El comando ssh puede ejecutar una sesión en un sistema remoto sin ejecutar una shell interactiva.

# Ejemplos de Secure Shell
El siguiente comando ssh inicia sesion en el servidor remoto hosta con el mismo nombre de usuario que el usuario local actual. En este ejemplo, el sistema remoto le solicita que se autentique con la contraseña de usuario developer1.

[developer1@host ~]$ ssh hosta
developer1@hosta's password: redhat
...output omitted...
[developer1@hosta ~]$
Use el comando exit para cerrar sesión en el sistema remoto.

[developer1@hosta ~]$ exit
logout
Connection to hosta closed.
[developer1@host ~]$
El siguiente comando ssh inicia sesión en el servidor remoto hosta con el nombre de usuario developer2. El sistema remoto le solicita que se autentique con la contraseña de usuario developer2.

[developer1@host ~]$ ssh developer2@hosta
developer2@hosta's password: shadowman
...output omitted...
[developer2@hosta ~]$
El siguiente comando ssh ejecuta el comando hostname en el sistema remoto hosta con el usuario developer2 sin acceder a la shell interactiva remota.

[developer1@host ~]$ ssh developer2@hosta hostname
developer2@hosta's password: shadowman
hosta.lab.example.com
[developer1@host ~]$
Este comando muestra el resultado en el terminal del sistema local.

# Identificación de usuarios remotos
El comando w muestra una lista de usuarios actualmente con sesión en el sistema. También muestra la ubicación del sistema remoto y los comandos que ejecutó el usuario.

[developer1@host ~]$ ssh developer1@hosta
developer1@hosta's password: redhat
[developer1@hosta ~]$ w -f
 16:13:38 up 36 min,  1 user,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
developer2   pts/0    172.25.250.10    16:13    7:30   0.01s  0.01s -bash
developer1   pts/1    172.25.250.10    16:24    3.00s  0.01s  0.00s w
[developer2@hosta ~]$

En la salida, se muestra que el usuario developer2 ha iniciado sesión en el sistema en el pseudoterminal 0 a las 16:13 el día de hoy desde el host con la dirección IP 172.25.250.10 y que ha estado inactivo en el prompt de shell durante siete minutos y treinta segundos. En la salida, también se muestra que el usuario developer1 ha iniciado sesión en el sistema en el pseudoterminal 1 y que ha estado inactivo durante tres segundos tras ejecutar el comando w.

# Claves de host SSH
SSH asegura la comunicación a través del cifrado con clave pública. Cuando un cliente SSH se conecta a un servidor SSH, el servidor le envía una copia de su clave pública al cliente antes de que este inicie sesión. Esta clave se usa con el fin de establecer el cifrado seguro para el canal de comunicación y autenticar el sistema del cliente.

Cuando un usuario ejecuta el comando ssh para conectarse a un servidor SSH, el comando verifica si tiene una copia de la clave pública del servidor en sus archivos de hosts locales conocidos. La clave puede estar preconfigurada en el archivo /etc/ssh/ssh_known_hosts, o el usuario puede tener el archivo ~/.ssh/known_hosts que contiene la clave en su directorio de inicio.

Si el cliente tiene una copia de la clave, el comando ssh comparará la clave de los archivos de hosts conocidos para ese servidor con el que recibió. Si las claves no coinciden, el cliente supone que el tráfico de red al servidor está comprometido y solicita al usuario que confirme si desea continuar o interrumpir la conexión.

# Comprobación estricta de la clave del host

El parámetro StrictHostKeyChecking se establece en el archivo ~/.ssh/config específico del usuario, en el archivo /etc/ssh/ssh_config de todo el sistema o especificando la opción -o StrictHostKeyChecking= del comando ssh.

Si el parámetro StrictHostKeyChecking se establece en yes, el comando ssh siempre interrumpe la conexión SSH cuando las claves públicas no coinciden.

Si el parámetro StrictHostKeyChecking se establece en no, el comando ssh habilita la conexión y agrega la clave del host de destino al archivo ~/.ssh/known_hosts.

Si la clave SSH del host de destino cambió desde la última vez que se conectó a ella, el comando ssh solicita su confirmación para iniciar sesión y aceptar la nueva clave.

Si acepta la nueva clave, se guarda una copia de la clave pública en el archivo ~/.ssh/known_hosts para confirmar automáticamente la identidad del servidor en las conexiones posteriores.

Nota: 
Red Hat recomienda establecer el parámetro StrictHostKeyChecking en yes en el archivo específico del usuario ~/.ssh/config o en el archivo de todo el sistema /etc/ssh/ssh_config para que el comando ssh interrumpa siempre la conexión SSH si las claves públicas no coinciden.

[developer1@host ~]$ ssh hostb
The authenticity of host 'hostb (172.25.250.12)' can't be established.
ECDSA key fingerprint is SHA256:qaS0PToLrqlCO2XGklA0iY7CaP7aPKimerDoaUkv720.
Are you sure you want to continue connecting (yes/no)? no
[developer1@host ~]$

Verifique la huella digital de la clave de host SSH del servidor de destino con el comando ssh-keygen. En este ejemplo, el comando ssh-keygen se ejecuta en el servidor de destino hostb.

El comando ssh-keygen muestra la huella digital de la clave para que pueda compararla con la salida del comando ssh y verificar que la clave es válida. Utilice las opciones -lf para enumerar la huella digital de la clave pública en el archivo de clave pública predeterminado del host.

Debido a que no puede conectarse a través de SSH, debe verificar la huella digital de la clave del host de destino iniciando sesión localmente. Use un método de comunicación fuera de banda para compartir claves públicas, como una llamada telefónica o una videoconferencia.

[developer1@hostb ~]$ ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub
256 SHA256:qaS0PToLrqlCO2XGklA0iY7CaP7aPKimerDoaUkv720 root@server (ECDSA)

Después de verificar la clave en el host de destino, puede aceptar la clave y conectarse al host de destino.

[developer1@host ~]$ ssh hostb
The authenticity of host 'hostb (172.25.250.12)' can't be established.
ECDSA key fingerprint is SHA256:qaS0PToLrqlCO2XGklA0iY7CaP7aPKimerDoaUkv720.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'hostb,172.25.250.12' (ECDSA) to the list of known hosts.
developer1@hostb's password: redhat
...output omitted...
[developer1@hostb ~]$
# Gestión de claves de hosts conocidas para 

La información sobre los sistemas remotos conocidos y sus claves se almacena en los siguientes lugares:

El archivo /etc/ssh/ssh_known_hosts de todo el sistema.

El archivo ~/.ssh/known_hosts en el directorio de inicio de cada usuario.

El archivo /etc/ssh/ssh_known_hosts es un archivo de todo el sistema que almacena las claves públicas para los hosts conocidos por el sistema. Debe crear y gestionar este archivo, ya sea manualmente o mediante algún método automatizado, como el uso de Ansible o un script que use la utilidad ssh-keyscan.

Es posible que la clave pública de un servidor haya cambiado porque la clave se perdió debido a una falla en el disco duro o se reemplazó por alguna razón legítima. En ese caso, para iniciar sesión correctamente en ese sistema, el archivo /etc/ssh/ssh_known_hosts debe modificarse para reemplazar la entrada de clave pública anterior con la nueva clave pública.

Si se conecta a un sistema remoto y la clave pública de ese sistema no está en el archivo /etc/ssh/ssh_known_hosts, el cliente SSH busca la clave en el archivo ~/.ssh/known_hosts.

Cada entrada de clave de host conocida consta de una línea que contiene tres campos:

El primer campo es una lista de nombres de host y direcciones IP que comparten la clave pública.

El segundo campo es el algoritmo de cifrado que se usa para la clave.

El último campo es la clave en sí.

[developer1@host ~]$ cat ~/.ssh/known_hosts
server1 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOmiLKMExRnsS1g7OTxMsOmgHuUSGQBUxHhuUGcv19uT
server1 ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC8WDOooY+rh6NPa9yhLsNQXBqcQknTL/WSd3zPvHLLd7KaC4IiEUxnwbfLBit8tRcirbQFxO20Am
...output omitted...
# Solución de problemas de la clave de host
Si la dirección IP o la clave pública del sistema remoto cambian y usted intenta conectarse a ese sistema nuevamente a través de SSH, el cliente SSH detecta que la entrada de clave para ese sistema en el archivo ~/.ssh/known_hosts ya no es válida. Un mensaje de advertencia indica que la identificación del host remoto ha cambiado y que debe modificar la entrada de la clave.

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@    WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!     @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
Someone could be eavesdropping on you right now (man-in-the-middle attack)!
It is also possible that a host key has just been changed.
The fingerprint for the ECDSA key sent by the remote host is
SHA256:hxttxb/qVi1/ycUU2wXF6mfGH++Ya7WYZv0r+tIkg4I.
Please contact your system administrator.
Add correct host key in /home/user/.ssh/known_hosts to get rid of this message.
Offending ECDSA key in /home/user/.ssh/known_hosts:12
ECDSA host key for server1.example.com has changed and you have requested strict checking.
Host key verification failed.
Si no sabe por qué ha cambiado la clave, verifique la nueva huella digital de la clave, ya que esta clave podría ser un ataque real a su red. Use un método fuera de banda para la verificación, como hablar con el administrador de sistemas del sistema objetivo.

Si sabe por qué ha cambiado la clave, por ejemplo, un cambio de dirección IP, resuelva este problema eliminando la entrada de clave relevante del archivo ~/.ssh/known_hosts y, a continuación, vuelva a conectarse al sistema para recibir la nueva entrada de clave.

El número de línea de la entrada de clave relevante se especifica en el mensaje de advertencia. También puede buscar y eliminar la entrada de clave relevante ejecutando el siguiente comando:

[developer1@host ~]$ ssh-keygen -R remotesystemname -f ~/.ssh/known_hosts
# Host remotesystemname found: line 12
/home/user/.ssh/known_hosts updated.
Original contents retained as /home/user/.ssh/known_hosts.old