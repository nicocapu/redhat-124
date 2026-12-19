Montaje manual de sistemas de archivos
Para acceder al sistema de archivos en un dispositivo de almacenamiento extraíble, debe montar el dispositivo de almacenamiento. Con el comando mount, el usuario root puede montar un sistema de archivos manualmente. El primer argumento del comando mount especifica el sistema de archivos que se debe montar. El segundo argumento especifica el directorio como punto de montaje en la jerarquía de sistemas de archivos.

Puede montar el sistema de archivos de una de las siguientes maneras con el comando mount:

Con el nombre del archivo del dispositivo en el directorio /dev.

Con el UUID, un identificador único universal del dispositivo.

A continuación, identifique el dispositivo para montar, asegúrese de que exista el punto de montaje y monte el dispositivo en el punto de montaje.

Nota
Si monta un sistema de archivos con el comando mount y luego reinicia su sistema, el sistema de archivos no se vuelve a montar automáticamente. El curso Red Hat System Administration II (RH134) explica cómo montar sistemas de archivos de forma persistente con el archivo /etc/fstab.

Identificación del dispositivo de bloque
Un dispositivo de almacenamiento conectable en funcionamiento, ya sea como unidad de disco duro (HDD) o dispositivo de estado sólido (SSD) o un portadiscos de almacenamiento USB, pueden conectarse a un puerto diferente cada vez que se conectan a un sistema. Use el comando lsblk para enumerar los detalles de un dispositivo de bloque especificado o todos los dispositivos disponibles.

[root@host ~]# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda    252:0    0   10G  0 disk
├─vda1 252:1    0    1M  0 part
├─vda2 252:2    0  200M  0 part /boot/efi
├─vda3 252:3    0  500M  0 part /boot
└─vda4 252:4    0  9.3G  0 part /
vdb    252:16   0    5G  0 disk
vdc    252:32   0    5G  0 disk
vdd    252:48   0    5G  0 disk
El tamaño de la partición ayuda a identificar el dispositivo cuando se desconoce el nombre de la partición. Por ejemplo, considerando la salida anterior, si el tamaño de la partición identificada es de 9.3 GB, monte la partición /﻿dev/vda4.

Montar el sistema de archivos con el nombre de la partición
El siguiente ejemplo monta la partición /dev/vda4 en el punto de montaje /mnt/data.

[root@host ~]# mount /dev/vda4 /mnt/data
El directorio de punto de montaje debe existir antes de montar el sistema de archivos. El directorio /mnt existe de forma predeterminada para usarse como punto de montaje temporal.

Importante
Si un directorio que se usa como punto de montaje no está vacío, los archivos existentes están ocultos y no se podrá acceder a ellos cuando se monte allí un sistema de archivos. Se puede acceder a los archivos originales nuevamente después de desmontar el sistema de archivos montado.

El orden de detección de dispositivos y la denominación de dispositivos de almacenamiento pueden cambiar cuando se agregan o eliminan dispositivos en un sistema. Se recomienda usar un identificador de dispositivo que no cambie para montar sistemas de archivos de manera consistente.

Montar el sistema de archivos con la partición UUID
Un identificador estable que está asociado con un sistema de archivos es su identificador único universal (UUID). El UUID se almacena en el superbloque del sistema de archivos y se crea cuando se crea el sistema de archivos.

El comando lsblk -fp detalla la ruta completa del dispositivo, los UUID y los puntos de montajes, así como el tipo de sistema de archivos en la partición. El punto de montaje está en blanco cuando el sistema de archivos no está montado.

[root@host ~]# lsblk -fp
NAME        FSTYPE FSVER LABEL UUID                   FSAVAIL FSUSE% MOUNTPOINTS
/dev/vda
├─/dev/vda1
├─/dev/vda2 vfat   FAT16       7B77-95E7              192.3M     4% /boot/efi
├─/dev/vda3 xfs          boot  2d67e6d0-...-1f091bf1  334.9M    32% /boot
└─/dev/vda4 xfs          root  efd314d0-...-ae98f652    7.7G    18% /
/dev/vdb
/dev/vdc
/dev/vdd
Monte el sistema de archivos por el UUID del sistema de archivos.

[root@host ~]# mount UUID="efd314d0-b56e-45db-bbb3-3f32ae98f652" /mnt/data
Montaje automático de dispositivos de almacenamiento extraíbles
Con el entorno de escritorio gráfico, el sistema monta automáticamente medios de almacenamiento extraíbles cuando se detecta la presencia de medios.

El dispositivo de almacenamiento extraíble se monta en la ubicación /run/media/USERNAME/LABEL. USERNAME es el nombre del usuario que ha iniciado sesión en el entorno gráfico. LABEL es un identificador, que suele ser la etiqueta en el medio de almacenamiento.

Para desconectar de forma segura un dispositivo extraíble, primero desmonte manualmente todos los sistemas de archivos en el dispositivo.

Desmontaje de sistemas de archivos
Los procedimientos de apagado y reinicio del sistema desmontan todos los sistemas de archivos automáticamente. Todos los datos del sistema de archivos se vacían en el dispositivo de almacenamiento para garantizar la integridad de los datos del sistema de archivos.

Aviso
Los datos del sistema de archivos usan la memoria caché durante el funcionamiento normal. Debe desmontar los sistemas de archivos de una unidad extraíble antes de desconectar la unidad. El procedimiento de desmontaje vacía los datos en el disco antes de liberar la unidad.

Para desmontar un sistema de archivos, el comando umount usa el punto de montaje como argumento.

[root@host ~]# umount /mnt/data
No se puede desmontar cuando el sistema de archivos montado está en uso. Para que el comando umount se ejecute correctamente, todos los procesos deben dejar de acceder a los datos en el punto de montaje.

En el siguiente ejemplo, el comando umount falla porque la shell usa el directorio /mnt/data como su directorio de trabajo actual y, por lo tanto, genera un mensaje de error.

[root@host ~]# cd /mnt/data
[root@host data]# umount /mnt/data
umount: /mnt/data: target is busy.
El comando lsof enumera todos los archivos abiertos y los procesos que acceden al sistema de archivos. La lista contribuye a identificar los procesos que actualmente impiden un correcto desmontaje del sistema de archivos.

[root@host data]# lsof /mnt/data
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
bash    1593 root  cwd    DIR 253,17        6  128 /mnt/data
lsof    2532 root  cwd    DIR 253,17       19  128 /mnt/data
lsof    2533 root  cwd    DIR 253,17       19  128 /mnt/data
Identifique y espere a que los procesos se completen o envíe la señal SIGTERM o SIGKILL para finalizarlos. En este caso, basta con cambiar a un directorio en funcionamiento actual que esté fuera del punto de montaje.

[root@host data]# cd
[root@host ~]# umount /mnt/data