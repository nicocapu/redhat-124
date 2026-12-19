Este comando garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start ssh-customize
Instrucciones

Desde workstation, abra una sesión de SSH en la máquina serverb con el usuario student.

[student@workstation ~]$ ssh student@serverb
[student@serverb ~]$

Use el comando su para cambiar al usuario operator2 en la máquina serverb. Use redhat como contraseña para el usuario operator2.

[student@serverb ~]$ su - operator2
Password: redhat
[operator2@serverb ~]$

Use el comando ssh-keygen para generar claves SSH. No ingrese ninguna frase de contraseña para las claves.

[operator2@serverb ~]$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/operator2/.ssh/id_rsa): Enter
Created directory '/home/operator2/.ssh'.
Enter passphrase (empty for no passphrase): Enter
Enter same passphrase again: Enter
Your identification has been saved in /home/operator2/.ssh/id_rsa.
Your public key has been saved in /home/operator2/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:LN5x1irX0OWxgyd/qhATNgZWOtLUj16EZkM1JHkCR+I operator2@serverb.lab.example.com
The key's randomart image is:
+---[RSA 3072]----+
|        *=+      |
|       = =O.o.   |
|      . Eo=B  o  |
|       o +.=o+ o |
|      . S..= =  |
|     . o +. + . |
|      . o + . . .|
|         o .   o |
|            ...  |
+----[SHA256]-----+

Use el comando ssh-copy-id para enviar la clave pública del par de claves SSH al usuario operator2 en la máquina servera. Use redhat como contraseña para el usuario operator2 en servera.

[operator2@serverb ~]$ ssh-copy-id operator2@servera
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/operator2/.ssh/id_rsa.pub"
The authenticity of host 'servera (172.25.250.10)' can't be established.
ED25519 key fingerprint is SHA256:h/hEJa/anxp6AP7BmB5azIPVbPNqieh0oKi4KWOTK80.
Are you sure you want to continue connecting (yes/no)? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
operator2@servera's password: redhat
Number of key(s) added: 1
Now try logging into the machine, with:   "ssh 'operator2@servera'"
and check to make sure that only the key(s) you wanted were added.

Confirme que pueda iniciar sesión correctamente en la máquina servera con el usuario operator2 por medio de las claves SSH.

Abra una sesión de SSH en la máquina servera con el usuario operator2.

[operator2@serverb ~]$ ssh operator2@servera
...output omitted...
[operator2@servera ~]$

El comando ssh anterior usó claves SSH para la autenticación.

Cierre sesión en la máquina servera.

[operator2@servera ~]$ exit
logout
Connection to servera closed.

Confirme que pueda iniciar sesión correctamente en la máquina servera con el usuario root y la contraseña redhat.

Abra una sesión de SSH en la máquina servera con el usuario root y la contraseña redhat.

[operator2@serverb ~]$ ssh root@servera
root@servera's password: redhat
...output omitted...
[root@servera ~]#

El comando ssh anterior usó la contraseña del superusuario para la autenticación porque las claves SSH no existen para el superusuario.

Cierre sesión en la máquina servera.

[root@servera ~]# exit
logout
Connection to servera closed.
[operator2@serverb ~]$

Confirme que pueda iniciar sesión correctamente en la máquina servera con el usuario operator3 y la contraseña redhat.

Abra una sesión de SSH en la máquina servera con el usuario operator3 y la contraseña redhat.

[operator2@serverb ~]$ ssh operator3@servera
operator3@servera's password: redhat
...output omitted...
[operator3@servera ~]$

El comando ssh anterior usó la contraseña del usuario operator3 para la autenticación porque las claves SSH no existen para el usuario operator3.

Cierre sesión en la máquina servera.

[operator3@servera ~]$ exit
logout
Connection to servera closed.
[operator2@serverb ~]$

Configure el servicio sshd en la máquina servera para evitar que los usuarios inicien sesión con el usuario root. Use la contraseña redhat para el superusuario cuando sea necesario.

Abra una sesión de SSH en la máquina servera con el usuario operator2 con las claves SSH.

[operator2@serverb ~]$ ssh operator2@servera
...output omitted...
[operator2@servera ~]$

En la máquina servera, cambie al usuario root. Use redhat como contraseña para el usuario root.

[operator2@servera ~]$ su -
Password: redhat
[root@servera ~]#

Establezca PermitRootLogin en no en el archivo /etc/ssh/sshd_config y vuelva a cargar el servicio sshd. Puede usar el comando vim /etc/ssh/sshd_config para editar el archivo de configuración del servicio sshd.

...output omitted...
PermitRootLogin no
...output omitted...
[root@servera ~]# systemctl reload sshd

Nota:
    De manera alternativa, puede anular el comportamiento predeterminado del comando ssh mediante las opciones -o PubkeyAuthentication y -o PasswordAuthentication. De ese modo, puede habilitar o deshabilitar el parámetro para la ejecución de un solo comando. Este enfoque resulta especialmente útil para probar cambios de parámetros sin necesidad de modificar el archivo /etc/ssh/sshd_config.

Abra otro terminal en workstation y abra una sesión de SSH en la máquina serverb con el usuario operator2. Desde la máquina serverb, intente iniciar sesión en la máquina servera con el usuario root. Este comando debería fallar porque ha deshabilitado el inicio de sesión del usuario root mediante SSH en el paso anterior.

Nota:
    Para su comodidad, el inicio de sesión sin contraseña ya está configurado entre workstation y serverb en el entorno del aula.

[student@workstation ~]$ ssh operator2@serverb
...output omitted...
[operator2@serverb ~]$ ssh root@servera
root@servera's password: redhat
Permission denied, please try again.
root@servera's password: redhat
Permission denied, please try again.
root@servera's password: redhat
root@servera: Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password).

Por defecto, el comando ssh intenta realizar la autenticación por medio de la autenticación basada en claves primero y, luego, si ese método falla, mediante la autenticación basada en contraseñas.

Configure el servicio sshd en la máquina servera para permitir que los usuarios realicen la autenticación por medio de claves SSH solamente, en lugar de usar sus contraseñas.

Regrese al primer terminal que tiene la shell del usuario root activa en la máquina servera. Establezca el parámetro PasswordAuthentication en no en el archivo /etc/ssh/sshd_config y vuelva a cargar el servicio sshd. Puede usar el comando vim /etc/ssh/sshd_config para editar el archivo de configuración del servicio sshd.

...output omitted...
PasswordAuthentication no
...output omitted...
[root@servera ~]# systemctl reload sshd

Vaya al segundo terminal con la shell activa del usuario operator2 en la máquina serverb e intente iniciar sesión en la máquina servera con el usuario operator3. Este comando debería fallar porque las llaves SSH no están configuradas para el usuario operator3 y el servicio sshd en la máquina servera no permite el uso de contraseñas para la autenticación.

[operator2@serverb ~]$ ssh operator3@servera
operator3@servera: Permission denied (publickey,gssapi-keyex,gssapi-with-mic).

Regrese al primer terminal que tiene la shell del usuario root activa en la máquina servera. Verifique que PubkeyAuthentication esté habilitado en el archivo /etc/ssh/sshd_config. Puede usar el comando vim /etc/ssh/sshd_config para ver el archivo de configuración del servicio sshd.

...output omitted...
#PubkeyAuthentication yes
...output omitted...

La línea PubkeyAuthentication contiene comentarios. Las líneas comentadas indican los valores predeterminados de un parámetro. La autenticación de clave pública de SSH está activa de forma predeterminada, como lo indica la línea comentada.

Regrese al segundo terminal con la shell activa del usuario operator2 en la máquina serverb e intente iniciar sesión en la máquina servera con el usuario operator2. Este comando debería obtener un resultado satisfactorio porque las claves SSH están configuradas para que el usuario operator2 inicie sesión en la máquina servera desde la máquina serverb.

[operator2@serverb ~]$ ssh operator2@servera
...output omitted...
[operator2@servera ~]$

Desde el segundo terminal, salga de la shell del usuario operator2 en las máquinas servera y serverb.

[operator2@servera ~]$ exit
logout
Connection to servera closed.
[operator2@serverb ~]$ exit
logout
Connection to serverb closed.
[student@workstation ~]$

Cierre el segundo terminal en la máquina workstation.

[student@workstation ~]$ exit

Desde el primer terminal, salga de la shell del usuario root en la máquina servera.

[root@servera ~]# exit
logout

Desde el primer terminal, salga de la shell del usuario operator2 en las máquinas servera y serverb.

[operator2@servera ~]$ exit
logout
Connection to servera closed.
[operator2@serverb ~]$ exit
logout
[student@serverb ~]$

Cierre la sesión de serverb y regrese a la shell del usuario student en workstation.

[student@serverb ~]$ exit
logout
Connection to serverb closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish ssh-customize