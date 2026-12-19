[student@workstation ~]$ lab start processes-review
Instrucciones

En workstation, abra dos ventanas de terminal una al lado de la otra. En esta sección, estas terminales se denominan izquierda y derecha. En cada ventana de terminal, inicie sesión en serverb con el usuario student.

Cree el script process101 en el directorio /home/student/bin. El script process101 genera una carga de CPU artificial.

#!/bin/bash
while true
do
  var=1
  while (( var < 50000 ))
  do
    var=$(( var + 1 ))
  done
  sleep 1
done

En la shell de terminal derecha, ejecute la utilidad top.

En la shell de terminal izquierda, verifique la cantidad de CPU lógicas de la máquina virtual. Ejecute el script process101 en segundo plano.

En la shell de terminal derecha, observe la pantalla de top. Observe el ID del proceso (PID) y vea el porcentaje de CPU que usa el proceso process101. El porcentaje de CPU que usa el proceso debe oscilar entre el 10 % y el 15 %. Alterne la visualización de la utilidad top entre cargas, subprocesos y memoria. Regrese a la pantalla de uso de CPU de la utilidad top.

Desactive el uso de negrita en la pantalla. Guarde esta configuración para volver a usarla cuando se reinicie top. Confirme que los cambios están guardados.

Copie el script process101 en un nuevo archivo process102 y aumente la carga de CPU artificial a cien mil en el nuevo script. Inicie el proceso process102 en segundo plano.

En la shell de terminal derecha, verifique que el proceso se está ejecutando y que usa la mayoría de los recursos de la CPU. La carga debe ser del 25 % al 35 %.

El promedio de carga es inferior a 1. Copie process101 a un nuevo script denominado process103. Incremente el recuento de sumas a ochocientos mil. Inicie process103 en segundo plano. Confirme que el promedio de carga sea superior a 1. El promedio de carga puede tardar unos minutos en cambiar.

En la shell de terminal izquierda, cambie al usuario root. Suspenda el proceso process101. Enumere los trabajos restantes. Observe que el estado del proceso process101 ahora es T.

Reanude el proceso process101.

Finalice process101, process102 y process103 desde la línea de comandos. Verifique que los procesos ya no se muestren en top.

Detenga los procesos y regrese a la máquina workstation.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade processes-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish processes-review