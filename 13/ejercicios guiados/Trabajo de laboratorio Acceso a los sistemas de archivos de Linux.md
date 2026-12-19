Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start fs-review
Instrucciones

Los nombres de los dispositivos están determinados por tipo de bus y orden de detección durante el arranque. Los nombres de sus dispositivos pueden variar según el hardware. Por ejemplo, un disco de bus SCSI o SATA puede denominarse /dev/sda, mientras que un disco Virtio típico en una plataforma KVM se denomina /dev/vda. En su sistema, ubique el segundo dispositivo de bloque y reemplace el marcador de posición /dev/vdb1 en este ejercicio si es diferente.

En la máquina serverb con el usuario root, identifique el UUID para el dispositivo /dev/vdb1 y móntelo usando su UUID en el directorio /mnt/freespace.

Genere un informe de uso del disco para el directorio /usr/share. Guarde el resultado en el archivo /mnt/freespace/results.txt.

Busque todos los archivos que coincidan con la palabra clave rsyslog.conf y almacene el resultado en el archivo /﻿mnt/freespace/search1.txt.

Almacene en el archivo /mnt/freespace/search2.txt el resultado de la búsqueda de todos los archivos en el directorio /usr/share que tienen más de 50 MB y menos de 100 MB.

Regrese al sistema workstation con el usuario student.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade fs-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish fs-review