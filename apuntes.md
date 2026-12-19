la importancia de la simbologia:
para evitar errores cuando un usuario regular inicia la shell bash de linux el prompt finaliza con un signo de dolar ($) en cambio cuando el que inicia es un superusuario root con permisos especiales se ve que el prompt finaliza con un signo de gato (#) 

Componentes de los comandos:
Comando que se ejecuta, opciones que permiten ajustar el comportamiento del comando, argumentos que generalmente son destinos del comando
Comando: nombre del programa que se ejecuta
opciones: generalmente incluyen un signo menos o 2 ejemplo (-a o --a)
Argumentos: los argumentos generalmente indican un destino sobre el cual el comando debe actuar 
ejemplo: usermod -L user01

terminal: interfaz basada en texto que se usa para ingresar comandos
consola fisica: computadora, teclado y pantalla para entrada y salida
la consola fisica admite varias consolas virtuales cada una con su propio usuario

para acceder a un sistema remoto atraves de la red la forma mas comun es utilizar ssh
ejemplo:
[user@host ~]$ ssh remoteuser@remotehost
remoteuser@remotehost's password: password
[remoteuser@remotehost ~]$

el comando ssh cifra la conexion para proteger la comunicacion contra el espionaje y robo de contenido
por temas de seguridad algunos sistemas como las nuevas instancias en la nube no permiten que el usuario ingrese la password para iniciar sesion a traves de ssh, en su lugar se utiliza la autenticacion de clave publica 
ejemplo: 
[user@host ~]$ ssh -i mylab.pem remoteuser@remotehost
[remoteuser@remotehost ~]$

Nota: la primera vez que inicie sesion en una maquina nueva le mostrara una advertencia de ssh que no puede establecer la autenticidad del host

cada vez que se conecta un host remoto con ssh el host remoto envia su clave de host para autenticarse y compara la clave de host con una lista de claves de acceso, si la clave de host presenta cambios podria indicar que alguien esta tratando de fingir ser ese host para capturar la conexion
cerrar sesion desde un sistema remoto:
cuando haya terminado con la shell y desee salir puede ingresar el comando exit para finalizar la sesion