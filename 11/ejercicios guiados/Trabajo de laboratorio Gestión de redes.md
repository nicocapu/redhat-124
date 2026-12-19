Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start net-review
Instrucciones

Inicie sesión en la máquina serverb con el usuario student. Cambie al usuario root.

Cree una conexión con una configuración de red estática con los parámetros de configuración que figuran en la tabla.

Parámetro	Configuración
Nombre de la conexión	lab
Nombre de la interfaz	ethX (podría variar, use la interfaz con la dirección MAC 52:54:00:00:fa:0b)
Dirección IP	172.25.250.11/24
Dirección de puerta de enlace	172.25.250.254
Dirección DNS	172.25.250.254
Configure la conexión lab para que se inicie automáticamente y garantice que la conexión System eth0 no se inicie de forma automática.

Modifique la nueva conexión para que también use la dirección IP 10.0.1.1/24.

Configure el archivo hosts para que pueda hacer referencia a la dirección IP 10.0.1.1 con el nombre private.

Reinicie el sistema.

Verifique que la máquina serverb esté inicializada.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade net-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish net-review