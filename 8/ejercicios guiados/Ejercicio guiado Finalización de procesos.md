[student@workstation ~]$ lab start processes-kill

Instrucciones

En la máquina workstation, abra dos ventanas de terminal, una al lado de la otra. En esta sección, estas terminales se denominan izquierda y derecha. En cada terminal, use el comando ssh para iniciar sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
[student@servera ~]$

En la shell de terminal izquierda, cree el directorio /home/student/bin. Cree el script de shell instance en el nuevo directorio. Cambie los permisos del script para que sea ejecutable.

Cree el directorio /home/student/bin.

[student@servera ~]$ mkdir /home/student/bin

Cree el archivo de script instance en el directorio /home/student/bin. Presione la tecla i para ingresar al modo interactivo Vim. El archivo debe tener el siguiente contenido, como se muestra. Use el comando :wq para guardar el archivo.

[student@servera ~]$ cd /home/student/bin
[student@servera bin]$ vim /home/student/bin/instance
#!/bin/bash
while true; do
  echo -n "$@ " >> ~/instance_outfile
  sleep 5
done

Nota:

El script instance se ejecuta hasta que el proceso se termine. Adjunta argumentos de linea de comandos al archivo ~/instance_outfile una vez cada 5 segundos.

Haga el archivo de script instance ejecutable.

[student@servera bin]$ chmod +x /home/student/bin/instance

En la shell de terminal izquierda, cambie al directorio /home/student/bin/. Inicie tres procesos con el archivo de script instance, pasando los argumentos network, interface y connection. Inicie los procesos en segundo plano.

[student@servera bin]$ instance network &
[1] 3460
[student@servera bin]$ instance interface &
[2] 3482
[student@servera bin]$ instance connection &
[3] 3516

En la shell de terminal derecha, verifique que los tres procesos se estén adjuntando al archivo /home/student/instance_outfile.

[student@servera ~]$ tail -f ~/instance_outfile
network interface network connection interface network connection interface network
...output omitted...

En la shell de terminal izquierda, enumere los trabajos existentes.

[student@servera bin]$ jobs
[1]   Running                 instance network &
[2]-  Running                 instance interface &
[3]+  Running                 instance connection &

Use señales para suspender el proceso instance network. Verifique que el proceso instance network este configurado como Stopped. Verifique que el proceso network ya no anexe contenido al archivo ~/instance_output.

Detenga el proceso instance network. Verifique que el proceso este detenido.

[student@servera bin]$ kill -SIGSTOP %1
[1]+  Stopped                 instance network
[student@servera bin]$ jobs
[1]+  Stopped                 instance network
[2]   Running                 instance interface &
[3]-  Running                 instance connection &

Nota:

Este ejercicio guiado usa números de trabajo (%1, %2, etc.) para enviar señales, lo cual es apropiado en este contexto porque los procesos se inician en la misma sesión de shell y están disponibles las funciones de control de trabajo de Bash. Si lo desea, también puede identificar el ID del proceso principal (PPID) con ps aj y, en su lugar, enviar señales directamente a la shell principal o a los ID de procesos individuales (PID). Este enfoque es muy útil cuando se crean scripts o se trabaja en varias sesiones.

En la shell de terminal derecha, vea la salida del comando tail. Verifique que la palabra network ya no este anexada al archivo ~/instance_outfile.

...output omitted...
interface connection interface connection interface connection interface

En la shell de terminal izquierda, finalice el proceso instance interface. Verifique que el proceso instance interface haya desaparecido. Verifique que la salida del proceso instance interface ya no esté anexada al archivo ~/instance_outfile.

Finalice el proceso instance interface. Verifique que el proceso haya terminado.

[student@servera bin]$ kill -SIGTERM %2
[student@servera bin]$ jobs
[1]+  Stopped                 instance network
[2]   Terminated              instance interface
[3]-  Running                 instance connection &

En la shell de terminal derecha, vea la salida del comando tail. Verifique que la palabra interface ya no este anexada al archivo ~/instance_outfile.

...output omitted...
connection connection connection connection connection connection connection connection

En la shell de terminal izquierda, reanude el proceso instance network. Verifique que el proceso instance network este configurado como Running. Verifique que la salida del proceso instance network este anexada al archivo ~/instance_outfile.

Reanude el proceso instance network. Verifique que el proceso tenga el estado Running.

[student@servera bin]$ kill -SIGCONT %1
[student@servera bin]$ jobs
[1]+  Running                 instance network &
[3]-  Running                 instance connection &

En la shell de terminal derecha, vea la salida del comando tail. Verifique que la palabra network esté anexada al archivo ~/instance_outfile.

...output omitted...
network connection network connection network connection network connection network connection

En la shell de terminal izquierda, finalice los dos trabajos restantes. Verifique que no queden trabajos y que se haya detenido la salida.

Finalice el proceso instance network. A continuación, finalice el proceso instance connection.

[student@servera bin]$ kill -SIGTERM %1
[student@servera bin]$ kill -SIGTERM %3
[1]+ Terminated              instance network
[student@servera bin]$ jobs
[3]+ Terminated              instance connection

En la shell de terminal izquierda, enumere los procesos que se están ejecutando en todas las shells de terminales abiertas. Finalice los procesos tail. Verifique que los procesos ya no estén en funcionamiento.

Enumere todos los procesos en ejecución actuales. Refine la búsqueda para ver solo tail líneas.

[student@servera bin]$ ps -ef | grep tail
student   4581 31358  0 10:02 pts/0    00:00:00 tail -f /home/student/instance_outfile
student   4869  2252  0 10:33 pts/1    00:00:00 grep --color=auto tail
Finalice el proceso tail. Verifique que los procesos ya no estén ejecutándose.

[student@servera bin]$ pkill -SIGTERM tail
[student@servera bin]$ ps -ef | grep tail
student   4874  2252  0 10:36 pts/1    00:00:00 grep --color=auto tail

En la shell de terminal derecha, verifique que el comando tail ya no se está ejecutando.

...output omitted...
network connection network connection network connection Terminated
[student@servera ~]$

Cierre el terminal adicional. Regrese al sistema workstation con el usuario student.

[student@servera bin]$ exit
logout
Connection to servera closed.
[student@workstation ~]$

Finalizar

En la maquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish processes-kill