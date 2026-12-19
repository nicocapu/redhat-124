entrada en el archivo /etc/shadow:
[root@host ~]# cat /etc/shadow
...output omitted...
user03:$6$CSsXsd3rwghsdfarf:17933:0:99999:7:2:18113:

* user03: nombre de la cuenta del usuario
* $6$CSsXsd3rwghsdfarf : la contraseña con hash criptografico del usuario.
* 17933 : dias desde la epoca en que se cambio la contraseña por ultima vez, donde la epoca es 1970-01-01 en la zona horaria UTC.
* 0 : la cantidad minima de dias que deben transcurrir desde el ultimo cambio de contraseña antes de que el usuario pueda volver a cambiarla.
* 99999 : la cantidad maxima de dias sin un cambio de contraseña antes de que la contraseña caduque. Un campo vacio significa que la contraseña nunca caduca.
* 7 : la cantidad de dias para advertir al usuario que su contraseña caducara.
* 2 : la cantidad de dias sin actividad, comenzando con el dia en que caduco la contraseña, antes de que la cuenta se bloquee automaticamente.
* 18113 : el dia en que la cuenta caduca en dias desde la epoca. Un campo vacio significa que la cuenta nunca caduca
* Por lo general, el ultimo campo esta vacio y se reserva para su uso en el futuro.
# formato de contraseña con un hash criptografico

$6$CSsXcYG1L/4ZfHr/$2W6evvJahUfzfHpc9X.45Jc6H30E
cada dato esta delimitado por el signo de dolar $

* 6 : el algoritmo de hash usado para esta contraseña. Un 6 indica un hash SHA-512, el RHEL 9 predeterminado, un 1 indica MD5 y un 5 indica SHA-256.
* CSsXcYG1L/4ZfHr/ : el valor aleatorio en uso para aplicar hash criptografico a la contraseña; se elige originalmente al azar.
* 2W6evvJahUfzfHpc9X.45Jc6H30E : el hash criptografico de la contraseña del usuario; se combinan el valor aleatorio y la contraseña de texto sin formato y, luego, se aplica un hash criptografico para generar este hash de la contraseña.

# configuracion de vigencia de contraeñas

chage: se utiliza para implementar una politica de vigencia de contraseñas

ejemplo:
[root@host ~]# chage -m 0 -M 90 -W 7 -I 14 sysadmin05

* -m: antiguedad minima
* -M: vigencia maxima
* -W: periodo de advertencia
* -I: periodo de inactividad

ejemplo(se quiere establecer la caducidad de una cuenta en 30 dias a partir de hoy):

[root@host ~]# date +%F (1)
2022-03-10
[root@host ~]# date -d "+30 days" +%F (2)
2022-04-09
[root@host ~]# chage -E $(date -d "+30 days" +%F) cloudadmin10 (3)
[root@host ~]# chage -l cloudadmin10 | grep "Account expires" (4)
Account expires						: Apr 09, 2022

1. use el comando date para mostrar la fecha actual
2. use el comando date para obtener la fecha dentro de 30 dias
3. use el comando chage -E para cambiar la fecha de vencimiento para el usuario
4. use el comando chage -l para mostrar la politica de vigencia de la contraseña

si queremos que el usuario cambie su contraseña en el siguiente inicio de sesion se usa este comando

ejemplo:
[root@host ~]# chage -d 0 cloudadmin10
# ajuste de vigencia de contraseña para nuevos usuarios

para cambiar la configuracion de vigencia predeterminada se modifica /etc/login.defs que tiene los parametros clave

parametros clave:
* PASS_MAX_DAYS: establece la cantidad maxima de dias que una contraseña es valida
* PASS_MIN_DAYS: establece la cantidad minima de dias que deben pasar antes de cambiar la contraseña
* PASS_WARN_AGE: determina con cuantos dias de anticipacion el usuario recibe una advertencia acerca de la caducidad de la contraseña

para modificar el periodo de inactividad predeterminado y la fecha de caducidad de la cuenta se utiliza el archivo /etc/default/useradd

ejemplo:

[root@host ~]# cat /etc/default/useradd
...output omitted...
INACTIVE=21
EXPIRE=2025-12-31
...output omitted...


# restriccion de acceso

usermod -L: bloquea la cuenta de un usuario
ejemplo:
[root@host ~]# usermod -L sysadmin03
[user01@host ~]$ su - sysadmin03
Password: redhat
su: Authentication failure

para bloquear el usuario desde cierto dia  La fecha debe indicarse como la cantidad de dias desde 1970-01-01 o en el formato AAAA-MM-DD.

ejemplo: 
[root@host ~]# usermod -L -e 2022-08-14 cloudadmin10

# la shell nologin

La shell nologin actua como una shell de reemplazo para las cuentas de usuario que no estan destinadas a iniciar sesion de forma interactiva en el sistema. Es una buena practica de seguridad deshabilitar el inicio de sesion de una cuenta en el sistema, cuando la cuenta no lo requiere. Por ejemplo, un servidor de correo puede necesitar una cuenta para almacenar correos y una contraseña para que el usuario realice la autenticacion con un cliente de correo para recuperar correo. Dicho usuario no debe iniciar sesion directamente en el sistema.

Ante una situacion como la anterior, una solucion comun es definir la shell de inicio de sesion del usuario en /sbin/nologin. Si el usuario intenta iniciar sesion en el sistema directamente, la shell nologin cierra la conexion.

[root@host ~]# usermod -s /sbin/nologin newapp
[root@host ~]# su - newapp
Last login: Wed Feb  6 17:03:06 IST 2019 on pts/0
This account is currently not available.