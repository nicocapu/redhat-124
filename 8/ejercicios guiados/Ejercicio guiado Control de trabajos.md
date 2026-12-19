Instrucciones

En la máquina workstation, abra dos ventanas de terminal, una al lado de la otra. En esta sección, estos dos terminales se denominan izquierda y derecha. En cada terminal, inicie sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
[student@servera ~]$
En la shell de terminal izquierda, cree el directorio /home/student/bin. En el directorio /home/student/bin, cree un script de shell denominado control. Cambie los permisos del script para que sea ejecutable.

Cree el directorio /home/student/bin.

[student@servera ~]$ mkdir /home/student/bin

En el directorio /home/student/bin, cree un script denominado control. Para ingresar al modo de inserción de Vim, pulse la tecla i. Use el comando :wq para guardar el archivo y salir.

[student@servera ~]$ vim /home/student/bin/control
#!/bin/bash
while true; do
  echo -n "$@ " >> ~/control_outfile
  sleep 1
done

Haga el archivo control ejecutable.

[student@servera ~]$ chmod +x /home/student/bin/control

Ejecute el script control. El script anexa continuamente la palabra "técnico" y un espacio al archivo ~/control_outfile a intervalos de un segundo.

[student@servera ~]$ control technical

En la shell de terminal derecha, verifique que el nuevo proceso se escriba en el archivo /home/student/control_outfile.

[student@servera ~]$ tail -f ~/control_outfile
technical technical technical technical
...output omitted...

En la shell de terminal izquierda, presione Ctrl+z para suspender el proceso en ejecución. La shell devuelve el ID de trabajo entre corchetes. En la shell de terminal derecha, confirme que la salida del proceso esté detenida.

^Z
[1]+  Stopped                 control technical
[student@servera ~]$
technical technical technical technical
...no further output...

En la shell de terminal izquierda, vea la salida del comando jobs. Recuerde que el signo + indica el trabajo predeterminado. Reinicie el trabajo en segundo plano. En la shell de terminal derecha, verifique que la salida del proceso esté de nuevo activa.

Ver la lista de trabajos.

[student@servera ~]$ jobs
[1]+  Stopped                 control technical

Reinicie el trabajo control en segundo plano.

[student@servera ~]$ bg
[1]+ control technical &

Verifique que el trabajo control se esté ejecutando nuevamente.

[student@servera ~]$ jobs
[1]+  Running                 control technical &

En la shell de terminal derecha, confirme que el comando tail está produciendo la salida.

...output omitted...

technical technical technical technical technical technical technical technical
En la shell de terminal izquierda, inicie dos procesos control más para anexar al archivo ~/output. Use el comando del signo especial (&) para iniciar los procesos en segundo plano. Reemplace technical con documents y, luego, con database. Reemplazar los argumentos ayuda a diferenciar los tres procesos.

[student@servera ~]$ control documents &
[2] 6579
[student@servera ~]$ control database &
[3] 6654

En la shell de terminal izquierda, use el comando jobs para ver los tres procesos en ejecución. En la shell de terminal derecha, verifique que los tres procesos se estén adjuntando al archivo.

[student@servera ~]$ jobs
[1]   Running                 control technical &
[2]-  Running                 control documents &
[3]+  Running                 control database &
...output omitted...

technical documents database technical documents database technical documents database technical documents database
...output omitted...

Suspenda el proceso control technical. Confirme que esté suspendido. Finalice el proceso control documents y verifique que se ha finalizado.

En la shell de terminal izquierda, ponga en primer plano el proceso control technical. Presione Ctrl+z para suspender el proceso. Verifique que el proceso esté suspendido.

[student@servera ~]$ fg %1
control technical
^Z
[1]+  Stopped                 control technical
[student@servera ~]$ jobs
[1]+  Stopped                 control technical
[2]   Running                 control documents &
[3]-  Running                 control database &

En la shell de terminal derecha, verifique que el proceso control technical ya no está enviando la salida.

database documents  database documents  database
...no further output...

En la shell de terminal izquierda, ejecute el proceso control documents en primer plano. Presione Ctrl+c para finalizar el proceso. Verifique que el proceso haya terminado.

[student@servera ~]$ fg %2
control documents
​^C
[student@servera ~]$ jobs
[1]+  Stopped                 control technical
[3]-  Running                 control database &

En la shell de terminal derecha, verifique que el proceso control documents ya no está enviando la salida.

...output omitted...
database database database database database database database database
...no further output...

En la shell de terminal izquierda, vea los trabajos restantes. Los trabajos suspendidos tiene el estado T. Los otros trabajos en segundo plano están inactivos y tienen el estado S.

[student@servera ~]$ ps jT
 PPID   PID  PGID   SID TTY      TPGID STAT   UID   TIME COMMAND
 27277 27278 27278 27278 pts/1    28702 Ss    1000   0:00 -bash
 27278 28234 28234 27278 pts/1    28702 T     1000   0:00 /bin/bash /home/student/bin/control technical
 27278 28251 28251 27278 pts/1    28702 S     1000   0:00 /bin/bash /home/student/bin/control database
 28234 28316 28234 27278 pts/1    28702 T     1000   0:00 sleep 1
 28251 28701 28251 27278 pts/1    28702 S     1000   0:00 sleep 1
 27278 28702 28702 27278 pts/1    28702 R+    1000   0:00 ps jT

En la shell de terminal izquierda, vea los trabajos actuales. Finalice el proceso control database y verifique que se ha finalizado.

[student@servera ~]$ jobs
[1]+  Stopped                 control technical
[3]-  Running                 control database &

Use el comando fg con el ID de trabajo para ejecutar el proceso control database en primer plano. Presione Ctrl+c para finalizar el proceso. Verifique que el proceso haya terminado.

[student@servera ~]$ fg %3
control database
​^C
[student@servera ~]$ jobs
[1]+  Stopped                 control technical

En la shell de terminal derecha, use el comando, use el comando Ctrl+c para detener el comando tail. Elimine el archivo ~/control_outfile.

...output omitted...
​^C
[student@servera ~]$ rm ~/control_outfile

Cierre el terminal adicional. Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar