Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start ssh-review
Instrucciones

Desde la máquina workstation, inicie sesión en la máquina servera con el usuario student.

Cambie al usuario production1 en la máquina servera. Ingrese la contraseña redhat.

Genere claves SSH sin frase de contraseña para el usuario production1 en la máquina servera.

Envíe la clave pública del par de claves SSH al usuario production1 en la máquina serverb.

Verifique que el usuario production1 pueda iniciar sesión correctamente en la máquina serverb por medio de las claves SSH.

Configure el servicio sshd en serverb para evitar que los usuarios inicien sesión con el usuario root. Use redhat como la contraseña root.

Configure el servicio sshd en la máquina serverb para permitir que los usuarios realicen la autenticación por medio de claves SSH solamente, en lugar de usar sus contraseñas.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade ssh-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish ssh-review