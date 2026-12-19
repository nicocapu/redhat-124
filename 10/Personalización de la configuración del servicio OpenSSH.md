# Configuración del servidor OpenSSH
El daemon sshd proporciona el servicio OpenSSH. Puede configurar el servicio editando el archivo /﻿etc/ssh/sshd_config.

La configuración predeterminada del servidor OpenSSH funciona bien para varios casos de uso. Sin embargo, es posible que desee realizar algunos cambios para fortalecer la seguridad de su sistema. Es posible que desee prohibir el inicio de sesión remoto directo en la cuenta root, y es posible que desee prohibir la autenticación basada en contraseña (a favor de la autenticación de clave privada SSH).

# Prohibir al superusuario el inicio de sesión

Es una buena práctica prohibir el acceso directo a la cuenta de usuario root desde sistemas remotos. Algunos riesgos de permitir el inicio de sesión directo con el usuario root incluyen los siguientes casos:

El nombre de usuario root existe en cada sistema Linux de manera predeterminada; por lo tanto, un posible atacante solo tiene que adivinar la contraseña en lugar de una combinación de nombre de usuario y contraseña válidos. Este escenario reduce la complejidad para un atacante.

El usuario root tiene privilegios sin restricciones, por lo que su grado de vulnerabilidad puede generar un daño importantísimo en el sistema.

Desde una perspectiva de auditoría, puede ser difícil rastrear qué usuario autorizado inició sesión con el usuario root e hizo cambios. Si los usuarios deben iniciar sesión como un usuario regular y cambiar a la cuenta root, puede ver un evento de registro para proporcionar responsabilidad.

Importante:
    A partir de Red Hat Enterprise Linux 9, el parámetro PermitRootLogin se establece en el valor prohibit-password de forma predeterminada. Este valor impone el uso de autenticación basada en llaves en lugar de contraseñas para iniciar sesión con el usuario root y reduce el riesgo de ataques de fuerza bruta.

El servidor OpenSSH usa la configuración PermitRootLogin en el archivo /etc/ssh/sshd_config para permitir o prohibir a los usuarios que inicien sesión en el sistema con el usuario root como en el siguiente ejemplo:

PermitRootLogin yes

Si el parámetro PermitRootLogin se establece en el valor yes, cualquiera puede iniciar sesión con el usuario root de forma remota. Para evitar esta situación, defina el valor en no. Como alternativa, para evitar la autenticación basada en contraseñas, pero permitir la autenticación basada en claves privadas para root, establezca el parámetro PermitRootLogin en without-password.

El servidor SSH (sshd) debe recargarse para aplicar cualquier cambio.

[root@host ~]# systemctl reload sshd

# Prohibir la autenticación basada en contraseña para SSH
El hecho de permitir solo inicios de sesión mediante clave privada en la línea de comandos remota tiene ventajas:

Los atacantes no pueden usar ataques de adivinación de contraseñas para acceder de forma remota a cuentas conocidas en el sistema.

Con las llaves privadas protegidas con frase de contraseña, un atacante necesita tanto la frase de contraseña como una copia de la llave privada. Con las contraseñas, un atacante solo necesita la contraseña.

Mediante el uso de claves privadas protegidas con frase de contraseña junto con ssh-agent, la frase de contraseña se ingresa y se expone con menos frecuencia y el inicio de sesión es más conveniente para el usuario.

El servidor OpenSSH usa el parámetro PasswordAuthentication en el archivo /etc/ssh/sshd_config para controlar si los usuarios pueden usar la autenticación basada en contraseñas cuando inician sesión en el sistema.

PasswordAuthentication yes

El valor predeterminado yes para el parámetro PasswordAuthentication en el archivo /etc/ssh/sshd_config hace que el servidor SSH permita a los usuarios emplear la autenticación basada en contraseñas cuando inician sesión. El valor no para PasswordAuthentication evita que los usuarios empleen la autenticación basada en contraseñas.

Siempre que cambie el archivo /etc/ssh/sshd_config, debe volver a cargar el servicio sshd para que se apliquen los cambios.

Importante:
    Si desactiva la autenticación basada en contraseña para ssh, debe asegurarse de que el archivo ~/.ssh/authorized_keys del usuario en el servidor remoto se rellene con su clave pública, para que puedan iniciar sesión.