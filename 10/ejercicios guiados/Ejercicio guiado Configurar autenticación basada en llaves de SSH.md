Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start ssh-configure
Instrucciones

Inicie sesión en la máquina serverb con el usuario student.

[student@workstation ~]$ ssh student@serverb
...output omitted...
[student@serverb ~]$

Cambie al usuario operator1 en la máquina serverb. Use redhat como contraseña.

[student@serverb ~]$ su - operator1
Password: redhat
[operator1@serverb ~]$

Genere un conjunto de claves SSH. No ingrese una frase de contraseña.

[operator1@serverb ~]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/operator1/.ssh/id_rsa): Enter
Created directory '/home/operator1/.ssh'.
Enter passphrase (empty for no passphrase): Enter
Enter same passphrase again: Enter
Your identification has been saved in /home/operator1/.ssh/id_rsa.
Your public key has been saved in /home/operator1/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:JainiQdnRosC+xXh operator1@serverb.lab.example.com
The key's randomart image is:
+---[RSA 3072]----+
|E+*+ooo .        |
|.= o.o o .       |
|o.. = . . o      |
|+. + * . o .     |
|+ = X . S +      |
| + @ +   = .     |
|. + =   o        |
|.o . . . .       |
|o     o..        |
+----[SHA256]-----+

Envíe la clave pública del par de claves SSH al usuario operator1 en la máquina servera, con redhat como contraseña.

[operator1@serverb ~]$ ssh-copy-id operator1@servera
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/operator1/.ssh/id_rsa.pub"
The authenticity of host 'servera (172.25.250.10)' can't be established.
ED25519 key fingerprint is SHA256:h/hEJa/anxp6AP7BmB5azIPVbPNqieh0oKi4KWOTK80.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
operator1@servera's password: redhat

Number of key(s) added: 1

Now try logging in to the machine, with:   "ssh 'operator1@servera'"
and check to make sure that only the key(s) you wanted were added.

Ejecute el comando hostname en la máquina servera de forma remota usando el comando ssh sin acceder a la shell interactiva remota.

[operator1@serverb ~]$ ssh operator1@servera hostname
servera.lab.example.

El comando ssh anterior no le solicita una contraseña porque usa la clave privada sin frase de contraseña correspondiente a la clave pública exportada para realizar la autenticación con el usuario operator1 en la máquina servera.

Este enfoque no es seguro, ya que cualquier persona que tenga acceso al archivo de clave privada puede iniciar sesión en la máquina servera con el usuario operator1.

En el siguiente paso de este ejercicio, hará que su clave privada sea más segura cifrándola y protegiendo el acceso mediante la adición de una frase de contraseña.

Genere otro conjunto de claves SSH con el nombre predeterminado y sin una frase de contraseña y sobrescriba los archivos de claves SSH generados anteriormente. Intente conectarse a la máquina servera con las nuevas claves SSH. El comando ssh solicita una contraseña, ya que no puede autenticarse con la clave SSH. Ejecute nuevamente el comando ssh con la opción -v (detallado) para verificarlo.

Envíe la nueva clave pública del par de claves SSH al usuario operator1 en la máquina servera para reemplazar la clave pública anterior. Use la contraseña redhat para el usuario operator1 en la máquina servera. Ejecute el comando hostname en la máquina servera de forma remota usando el comando ssh sin acceder a la shell interactiva remota para verificar que esté funcionando otra vez.

Vuelva a generar otro conjunto de claves SSH con el nombre predeterminado y sin una frase de contraseña y sobrescriba los archivos de claves SSH generados anteriormente.

[operator1@serverb ~]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/operator1/.ssh/id_rsa): Enter
/home/operator1/.ssh/id_rsa already exists.
Overwrite (y/n)? y
Enter passphrase (empty for no passphrase): Enter
Enter same passphrase again: Enter
Your identification has been saved in /home/operator1/.ssh/id_rsa
Your public key has been saved in /home/operator1/.ssh/id_rsa.pub
...output omitted...

Intente conectarse a la máquina servera con las nuevas claves SSH. El comando ssh solicita una contraseña, ya que no puede autenticarse con la clave SSH. Presione Ctrl+c para salir del comando ssh cuando se le solicite una contraseña. Ejecute nuevamente el comando ssh con la opción -v (detallado) para verificarlo. Presione Ctrl+c nuevamente para salir del comando ssh cuando se le solicite una contraseña.

[operator1@serverb ~]$ ssh operator1@servera hostname
operator1@servera's password: ^C
[operator1@serverb ~]$ ssh -v operator1@servera hostname
OpenSSH_8.7p1, OpenSSL 3.0.1 14 Dec 2021
debug1: Reading configuration data /etc/ssh/ssh_config
debug1: Reading configuration data /etc/ssh/ssh_config.d/01-training.conf
...output omitted...
debug1: Next authentication method: publickey
debug1: Offering public key: /home/operator1/.ssh/id_rsa RSA SHA256:ad597Zf64xckV26xht8bjQbzqSPuOXQPXksGEWVsP80
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password
debug1: Trying private key: /home/operator1/.ssh/id_dsa
debug1: Trying private key: /home/operator1/.ssh/id_ecdsa
debug1: Trying private key: /home/operator1/.ssh/id_ecdsa_sk
debug1: Trying private key: /home/operator1/.ssh/id_ed25519
debug1: Trying private key: /home/operator1/.ssh/id_ed25519_sk
debug1: Trying private key: /home/operator1/.ssh/id_xmss
debug1: Next authentication method: password
operator1@servera's password: ^C

Envíe la nueva clave pública del par de claves SSH al usuario operator1 en la máquina servera para reemplazar la clave pública anterior. Use la contraseña redhat para el usuario operator1 en la máquina servera. Ejecute el comando hostname en la máquina servera de forma remota usando el comando ssh sin acceder a la shell interactiva remota para verificar que esté funcionando otra vez.

[operator1@serverb ~]$ ssh-copy-id operator1@servera
...output omitted...
operator1@servera's password: redhat

Number of key(s) added: 1

Now try logging in to the machine, with:   "ssh 'operator1@servera'"
and check to make sure that only the key(s) you wanted were added.
[operator1@serverb ~]$ ssh operator1@servera hostname
servera.lab.example.com
Genere otro conjunto de claves SSH protegidas con frase de contraseña. Guarde la clave como /home/operator1/.ssh/key2. Use redhatpass como la frase de contraseña de la llave privada.

[operator1@serverb ~]$ ssh-keygen -f .ssh/key2
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): redhatpass
Enter same passphrase again: redhatpass
Your identification has been saved in .ssh/key2.
Your public key has been saved in .ssh/key2.pub.
The key fingerprint is:
SHA256:OCtCjfPm5QrbPBgqb operator1@serverb.lab.example.com
The key's randomart image is:
+---[RSA 3072]----+
|O=X*             |
|OB=.             |
|E*o.             |
|Booo   .         |
|..= . o S        |
| +.o   o         |
|+.oo+ o          |
|+o.O.+           |
|+ . =o.          |
+----[SHA256]-----+

Envíe la llave pública del par de llaves protegidas con frase de contraseña al usuario operator1 en la máquina servera. El comando no le solicita una contraseña porque usa la clave pública de la clave privada sin frase de contraseña que exportó a la máquina servera en el paso anterior

[operator1@serverb ~]$ ssh-copy-id -i .ssh/key2.pub operator1@servera
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: ".ssh/key2.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys

Number of key(s) added: 1

Now try logging in to the machine, with:   "ssh 'operator1@servera'"
and check to make sure that only the key(s) you wanted were added.

Ejecute el comando hostname en la máquina servera de forma remota usando el comando ssh. Use la llave /home/operator1/.ssh/key2 como el archivo de identidad. Ingrese la frase de contraseña redhatpass que definió para la clave privada en el paso anterior.

El comando le solicita la frase de contraseña que usó para proteger la clave privada del par de claves SSH. Si un atacante obtiene acceso a la clave privada, no podrá usarla para acceder a otros sistemas porque la clave privada está protegida con una frase de contraseña. El comando ssh usa una frase de contraseña diferente del usuario operator1 en la máquina servera, por lo que los usuarios deben conocer ambas frases de contraseña.

[operator1@serverb ~]$ ssh -i .ssh/key2 operator1@servera hostname
Enter passphrase for key '.ssh/key2': redhatpass
servera.lab.example.com

Use el programa ssh-agent, como en el siguiente paso, para evitar escribir de forma interactiva la frase de contraseña al iniciar sesión con SSH. El uso del programa ssh-agent resulta más conveniente y más seguro cuando los administradores inician sesión en sistemas remotos con regularidad.

Ejecute el programa ssh-agent en la shell Bash y agregue la clave privada protegida con frase de contraseña (/home/operator1/.ssh/key2) del par de claves SSH a la sesión de shell.

El comando inicia el programa ssh-agent y configura esta sesión de shell para usarla. Luego, use el comando ssh-add para proporcionar la clave privada desbloqueada al programa ssh-agent.

[operator1@serverb ~]$ eval $(ssh-agent)
Agent pid 1729
[operator1@serverb ~]$ ssh-add .ssh/key2
Enter passphrase for .ssh/key2: redhatpass
Identity added: .ssh/key2 (operator1@serverb.lab.example.com)

Ejecute el comando hostname en la máquina servera de forma remota sin acceder a la shell interactiva remota. Use la llave /home/operator1/.ssh/key2 como el archivo de identidad.

El comando no le solicita que ingrese la frase de contraseña de forma interactiva.

[operator1@serverb ~]$ ssh -i .ssh/key2 operator1@servera hostname
servera.lab.example.com

Abra otro terminal en la máquina workstation e inicie sesión en la máquina serverb con el usuario student.

[student@workstation ~]$ ssh student@serverb
...output omitted...
[student@serverb ~]$

En la máquina serverb, cambie al usuario operator1 e inicie sesión de forma remota en la máquina servera. Use la clave /home/operator1/.ssh/key2 como el archivo de identidad para realizar la autenticación por medio de claves SSH.

Use el comando su para cambiar al usuario operator1. Use redhat como contraseña para el usuario operator1.

[student@serverb ~]$ su - operator1
Password: redhat
[operator1@serverb ~]$

Inicie sesión en la máquina servera con el usuario operator1.

El comando le solicita ingresar la frase de contraseña de manera interactiva porque no invoca la conexión SSH desde la misma shell que usó para iniciar el programa ssh-agent.

[operator1@serverb ~]$ ssh -i .ssh/key2 operator1@servera
Enter passphrase for key '.ssh/key2': redhatpass
...output omitted...
[operator1@servera ~]$

Salga y cierre todos los terminales adicionales y regrese a la máquina workstation.

Salga y cierre las ventanas de terminal extra. El comando exit hizo que saliera de la shell del usuario operator1, finalizando la sesión de la shell donde ssh-agent estaba activo, y volviera a la shell del usuario student en la máquina serverb.

[operator1@servera ~]$ exit
logout
Connection to servera closed.
[operator1@serverb ~]$
Regrese al sistema workstation con el usuario student.

[operator1@serverb ~]$ exit
logout
[student@serverb ~]$ exit
logout
Connection to serverb closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish ssh-configure