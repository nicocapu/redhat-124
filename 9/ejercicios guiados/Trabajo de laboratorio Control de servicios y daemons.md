Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start services-review
Instrucciones

Use el comando ssh para iniciar sesión en la máquina serverb con el usuario student. En la máquina serverb, inicie el servicio psacct.

Configure el servicio psacct para que se inicie en el arranque del sistema.

Detenga el servicio rsyslog.

Configure el servicio rsyslog para que no se inicie en el momento de arranque del sistema.

Reinicie la máquina serverb antes de evaluar el trabajo de laboratorio.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade services-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish services-review
