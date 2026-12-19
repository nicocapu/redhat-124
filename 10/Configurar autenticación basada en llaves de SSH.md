# Autenticación basada en claves de SSH
Puede configurar su cuenta para el acceso sin contraseña a los servidores SSH que tienen habilitada la autenticación basada en claves, que se basa en el cifrado de clave pública (PKI).

Para preparar su cuenta, genere un par de archivos de claves relacionados criptográficamente. Una clave es privada y solo la tiene usted. La segunda clave es su clave pública relacionada, que no es secreta. La clave privada actúa como su credencial de autenticación y debe almacenarse de forma segura. La clave pública se copia en su cuenta en servidores a los que accederá de forma remota, y verifica el uso de su clave privada.

Cuando inicia sesión en su cuenta en un servidor remoto, el servidor remoto usa su clave pública para cifrar un mensaje de desafío y enviarlo a su cliente SSH. Su cliente SSH debe demostrar que puede descifrar este mensaje, lo que demuestra que tiene la clave privada asociada. Si esta verificación se realiza correctamente, su solicitud es de confianza y se le permite el acceso sin proporcionar una contraseña.

Las contraseñas se pueden aprender o robar fácilmente, pero las claves privadas almacenadas de forma segura son más difíciles de comprometer.

# Generación de claves SSH
Use el comando ssh-keygen para crear un par de claves. De manera predeterminada, el comando ssh-keygen guarda sus claves privadas y públicas en los archivos ~/.ssh/id_rsa y ~/.ssh/id_rsa.pub, pero puede especificar un nombre diferente.

[user@host ~]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa): Enter
Created directory '/home/user/.ssh'.
Enter passphrase (empty for no passphrase): Enter
Enter same passphrase again: Enter
Your identification has been saved in /home/user/.ssh/id_rsa.
Your public key has been saved in /home/user/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:vxutUNPio3QDCyvkYm1 user@host.lab.example.com
The key's randomart image is:
+---[RSA 2048]----+
|                 |
|   .     .       |
|  o o     o      |
| . = o   o .     |
|  o + = S E .    |
| ..O o + * +     |
|.+% O . + B .    |
|=*oO . . + *     |
|++.     . +.     |
+----[SHA256]-----+

Puede elegir proporcionar una frase de contraseña a ssh-keygen, que se usa para cifrar su clave privada. Se recomienda usar una frase de contraseña, de modo que su clave privada no pueda ser usada por alguien que acceda a ella. Si establece una frase de contraseña, debe ingresar la frase de contraseña cada vez que use la clave privada. La frase de contraseña se usa localmente para descifrar su clave privada antes de usarla, a diferencia de su contraseña, que debe enviarse en texto sin cifrar a través de la red para su uso.

Puede usar el administrador de claves ssh-agent localmente, que almacena en caché su frase de contraseña al usarla por primera vez en una sesión de inicio de sesión, y luego proporciona la frase de contraseña para todos los usos posteriores de clave privada en la misma sesión de inicio de sesión. Este comando ssh-agent se analiza más adelante en esta sección.

En el siguiente ejemplo, se crea una clave privada protegida con frase de contraseña con la clave pública.

[user@host ~]$ ssh-keygen -f .ssh/key-with-pass
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): your_passphrase
Enter same passphrase again: your_passphrase
Your identification has been saved in .ssh/key-with-pass.
Your public key has been saved in .ssh/key-with-pass.pub.
The key fingerprint is:
SHA256:w3GGB7EyHUry4aOcNPKmhNKS7dl1YsMVLvFZJ77VxAo user@host.lab.example.com
The key's randomart image is:
+---[RSA 2048]----+
|    . + =.o ...  |
|     = B XEo o.  |
|  . o O X =....  |
| = = = B = o.    |
|= + * * S .      |
|.+ = o + .       |
|  + .            |
|                 |
|                 |
+----[SHA256]-----+

El comando ssh-keygen con la opción -f especifica los archivos en los que se guardan las claves. En el ejemplo anterior, el comando ssh-keygen guardó el par de claves en los archivos /home/user/.ssh/key-with-pass y /home/user/.ssh/key-with-pass.pub.

Aviso:
    Durante el uso del nuevo comando ssh-keygen, si especifica el nombre de un par de archivos de claves existente, incluido el par id_rsa predeterminado, sobrescribirá ese par de claves existente, que solo se puede restaurar si tiene una copia de seguridad (backup) de esos archivos. Al sobrescribir un par de claves, se pierde la clave privada original que se requiere para acceder a las cuentas que ha configurado con la clave pública correspondiente en los servidores remotos.

    Si no puede restaurar su clave privada local, pierde el acceso a los servidores remotos hasta que distribuya su nueva clave pública para reemplazar la clave pública anterior en cada servidor. Cree siempre copias de seguridad de sus claves en caso de que se sobrescriban o se pierdan.

Las claves SSH generadas se guardan de modo predeterminado en el subdirectorio .ssh de su directorio de inicio. Para funcionar correctamente, la clave privada debe ser legible y escribible solo por el usuario al que pertenece (permisos octales 600). La clave pública no es segura y cualquier persona en el sistema también puede leerla (permisos octales 644).

# Compartir la clave pública
Para configurar su cuenta remota para el acceso, copie su clave pública en el sistema remoto. El comando ssh-copy-id copia la clave pública del par de claves SSH en el sistema remoto. Puede especificar una clave pública específica con el comando ssh-copy-id o usar el archivo predeterminado ~/.ssh/id_rsa.pub.

[user@host ~]$ ssh-copy-id -i .ssh/key-with-pass.pub user@remotehost
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/user/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
user@remotehost's password: redhat
Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'user@remotehost'"
and check to make sure that only the key(s) you wanted were added.

Luego de colocar la clave pública, pruebe el acceso remoto con la clave privada correspondiente. Si la configuración es correcta, accede a su cuenta en el sistema remoto sin que se le solicite la contraseña de su cuenta. Si no especifica un archivo de llave privada, el comando ssh usa el archivo predeterminado ~/.ssh/id_rsa si existe.

Importante:
    Si configuró una frase de contraseña para proteger su llave privada, SSH solicitará la frase de contraseña en el primer uso. Sin embargo, si la autenticación de la clave se realiza correctamente, no se le solicita la contraseña de su cuenta.

[user@host ~]$ ssh -i .ssh/key-with-pass user@remotehost
Enter passphrase for key '.ssh/key-with-pass': your_passphrase
...output omitted...
[user@remotehost ~]$

# Autenticación no interactiva con el administrador de claves

Si cifra su clave privada con una frase de contraseña, debe ingresar la frase de contraseña cada vez que use la clave privada para la autenticación. Sin embargo, puede configurar el administrador de llaves ssh-agent para almacenar frases de contraseña en caché. Luego, cada vez que use SSH, el administrador de claves ssh-agent le proporcionará la frase de contraseña. El uso de un administrador de claves es conveniente y puede mejorar la seguridad dado que proporciona menos oportunidades para que otras personas observen su frase de contraseña.

El administrador de claves ssh-agent se puede configurar para que se inicie automáticamente al iniciar sesión. El entorno de escritorio gráfico GNOME puede iniciar y configurar automáticamente el administrador de claves ssh-agent. Si inicia sesión en un entorno de texto, debe iniciar el programa ssh-agent manualmente para cada sesión. Inicie el programa ssh-agent con el siguiente comando:

[user@host ~]$ eval $(ssh-agent)
Agent pid 10155

Cuando inicia manualmente el comando ssh-agent, ejecuta comandos de shell adicionales para establecer variables de entorno que se necesitan para usar con el comando ssh-add. Puede cargar manualmente su frase de contraseña de clave privada en el gestor de claves con el comando ssh-add.

Los siguientes comandos de ejemplo ssh-add agregan las claves privadas del archivo ~/.ssh/id_rsa predeterminado y después de un archivo ~/.ssh/key-with-pass:

[user@host ~]$ ssh-add
Identity added: /home/user/.ssh/id_rsa (user@host.lab.example.com)
[user@host ~]$ ssh-add .ssh/key-with-pass
Enter passphrase for .ssh/key-with-pass: your_passphrase
Identity added: .ssh/key-with-pass (user@host.lab.example.com)

El siguiente comando ssh usa el archivo de clave privada predeterminado para acceder a su cuenta en un servidor SSH remoto:

[user@host ~]$ ssh user@remotehost
Last login: Mon Mar 14 06:51:36 2022 from host.example.com
[user@remotehost ~]$

El siguiente comando ssh usa la clave privada ~/.ssh/key-with-pass para acceder a su cuenta en el servidor remoto. La clave privada en este ejemplo se descifró previamente y se agregó al gestor de claves ssh-agent, por lo que el comando ssh no le solicita la frase de contraseña para descifrar la clave privada.

[user@host ~]$ ssh -i .ssh/key-with-pass user@remotehost
Last login: Mon Mar 14 06:58:43 2022 from host.example.com
[user@remotehost ~]$

Cuando cierra sesión en una sesión que usó un administrador de claves ssh-agent, todas las frases de contraseña almacenadas en caché se borran de la memoria.


# Solución de problemas básicos de conexión SSH

SSH puede parecer complejo cuando el acceso remoto mediante la autenticación de par de claves no se realiza correctamente. El comando ssh proporciona tres niveles de detalle con las opciones -v, -vv y -vvv que respectivamente proporcionan cantidades cada vez mayores de información de depuración durante el uso del comando ssh.

En el siguiente ejemplo, se demuestra la información provista cuando se usa la opción de nivel de detalle más baja:

[user@host ~]$ ssh -v user@remotehost
OpenSSH_8.7p1, OpenSSL 3.0.1 14 Dec 2021 (1)
debug1: Reading configuration data /etc/ssh/ssh_config (2)
debug1: Reading configuration data /etc/ssh/ssh_config.d/01-training.conf
debug1: /etc/ssh/ssh_config.d/01-training.conf line 1: Applying options for *
debug1: Reading configuration data /etc/ssh/ssh_config.d/50-redhat.conf
...output omitted...
debug1: Connecting to remotehost [192.168.1.10] port 22. (3)
debug1: Connection established.
...output omitted...
debug1: Authenticating to remotehost:22 as 'user' (4)
...output omitted...
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password (5)
...output omitted...
debug1: Next authentication method: publickey (6)
debug1: Offering public key: /home/user/.ssh/id_rsa RSA SHA256:hDVJjD7xrUjXGZVRJQixxFV6NF/ssMjS6AuQ1+VqUc4 (7)
debug1: Server accepts key: /home/user/.ssh/id_rsa RSA SHA256:hDVJjD7xrUjXGZVRJQixxFV6NF/ssMjS6AuQ1+VqUc4 (8)
Authenticated to remotehost ([192.168.1.10]:22) using "publickey".
...output omitted...
[user@remotehost ~]$

(1) Versiones de OpenSSH y OpenSSL.

(2) Archivos de configuración OpenSSH.

(3) Conexión al host remoto.

(4) Intentar autenticar al usuario en el host remoto.

(5) Métodos de autenticación que permite el host remoto.

(6) Intentar autenticar al usuario con la clave SSH.

(7) Uso del archivo de claves /home/user/.ssh/id_rsa para autenticar.

(8) Los hosts remotos aceptan la clave SSH.

Si un intento de método de autenticación falla, un servidor SSH remoto fallará a otros métodos de autenticación permitidos hasta que se prueben todos los métodos disponibles. En el siguiente ejemplo, se demuestra un acceso remoto con una clave SSH que falla, pero luego el servidor SSH ofrece autenticación por contraseña que se realiza correctamente.

[user@host ~]$ ssh -v user@remotehost
...output omitted...
debug1: Next authentication method: publickey
debug1: Offering public key: /home/user/.ssh/id_rsa RSA SHA256:bsB6l5R184zvxNlrcRMmYd32oBkU1LgQj09dUBZ+Z/k
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,password
...output omitted...
debug1: Next authentication method: password
user@remotehost's password: password
Authenticated to remotehost ([172.25.250.10]:22) using "password".
...output omitted...
[user@remotehost ~]$


# Configuración del cliente SSH

Puede crear el archivo ~/.ssh/config para preconfigurar las conexiones SSH. Dentro del archivo de configuración, puede especificar parámetros de conexión, como usuarios, llaves y puertos para hosts específicos. Este archivo elimina la necesidad de especificar manualmente los parámetros de los comandos cada vez que se conecta a un host. Considere el siguiente archivo ~/.ssh/config, que preconfigura dos conexiones de host con diferentes usuarios y llaves:

[user@host ~]$ cat ~/.ssh/config
host servera
     HostName                      servera.example.com
     User                          usera
     IdentityFile                  ~/.ssh/id_rsa_servera

host serverb
     HostName                      serverb.example.com
     User                          userb
     IdentityFile                  ~/.ssh/id_rsa_serverb