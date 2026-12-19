Conceptos de la administración del almacenamiento
Red Hat Enterprise Linux (RHEL) usa Extents File System (XFS) como sistema de archivos local predeterminado. RHEL admite el sistema de archivos Extended File System (ext4) para administrar archivos locales. A partir de RHEL 9, el sistema de archivos Extensible File Allocation Table (exFAT) es compatible con el uso de medios extraíbles. En un clúster de servidores empresariales, los discos compartidos usan el sistema de archivos Global File System 2 (GFS2) para gestionar el acceso simultáneo de varios nodos.

Sistemas de archivos y puntos de montaje
Acceder al contenido de un sistema de archivos montándolo en un directorio vacío. Este directorio se llama punto de montaje. Cuando el directorio esté montado, use el comando ls para enumerar su contenido. Muchos sistemas de archivos se montan automáticamente cuando se inicia el sistema.

Un punto de montaje difiere ligeramente de una letra de unidad de Microsoft Windows, donde cada sistema de archivos es una entidad separada. Los puntos de montaje permiten que varios dispositivos del sistema de archivos estén disponibles en una única estructura de árbol. Este punto de montaje es similar a las carpetas montadas en NTFS en Microsoft Windows.

Sistemas de archivos, almacenamiento y dispositivos de bloque
Un dispositivo de bloque es un archivo que proporciona acceso de bajo nivel a dispositivos de almacenamiento. Un dispositivo de bloque que representa una unidad de disco duro o un dispositivo de estado sólido (SSD) generalmente se particiona en varios dispositivos de bloque más pequeños, y una partición debe formatearse con un sistema de archivos antes de que se pueda montar su sistema de archivos.

El directorio /dev almacena archivos de dispositivos de bloque, que RHEL crea automáticamente para todos los dispositivos. En los sistemas RHEL, el primer disco duro Serial ATA (SATA), Serial Attached SCSI (SAS), SCSI o USB detectado se denomina dispositivo /dev/sda, el segundo es el dispositivo /dev/sdb, y así sucesivamente. Estos nombres representan el disco duro en su totalidad.

Tabla 13.1. Nomenclatura de dispositivos de bloque

Tipo de dispositivo	Patrón de nomenclatura de dispositivos
Almacenamiento adjunto a SATA/SAS/USB (unidad SCSI)	/dev/sda, /dev/sdb, /dev/sdc,…​
virtio-blk almacenamiento paravirtualizado (VM)	/dev/vda, /dev/vdb, /dev/vdc,…​
virtio-scsi almacenamiento paravirtualizado (VM)	/dev/sda, /dev/sdb, /dev/sdc,…​
Almacenamiento adjunto a NVMe (SSD)	/dev/nvme0, /dev/nvme1,…​
Almacenamiento SD/MMC/eMMC (tarjetas SD)	/dev/mmcblk0, /dev/mmcblk1,…​

Particiones del disco
Por lo general, un dispositivo de almacenamiento se divide en varias particiones.

Con las particiones, puede compartimentar un disco; las diferentes particiones pueden formatearse con diferentes sistemas de archivos o usarse para otros fines. Por ejemplo, una partición puede contener directorios de inicio de un usuario mientras que otra partición puede contener registros y datos del sistema. Incluso cuando la partición del directorio de inicio se cargue con datos, la partición del sistema puede seguir teniendo espacio disponible.

Las particiones son dispositivos de bloque por derecho propio. Por ejemplo, en el primer almacenamiento adjunto a SATA, la primera partición es el disco /dev/sda1. La segunda partición del mismo almacenamiento es el disco /dev/sda2. La tercera partición en el tercer dispositivo de almacenamiento conectado a SATA es el disco /dev/sdc3, y así sucesivamente. Los dispositivos de almacenamiento paravirtualizados tienen un sistema de nomenclatura similar. Por ejemplo, en el primer almacenamiento, la primera partición es el disco /dev/vda1. La segunda partición en el segundo dispositivo de almacenamiento es el disco /dev/vdb2, y así sucesivamente.

Los nombres del dispositivo SSD adjunto a NVMe nombran sus particiones de manera diferente a los dispositivos adjuntos a SATA. Para los dispositivos de almacenamiento NVMe, la parte nvmeX del nombre se refiere al dispositivo, la parte nY se refiere al espacio de nombres y la parte pZ se refiere a la partición. Por ejemplo, la primera partición para el primer espacio de nombres en el primer disco es la partición /dev/nvme0n1p1. La tercera partición para el primer nombre de espacio en el segundo disco es la partición /dev/nvme1n1p3, y así sucesivamente.

Las tarjetas SD o MMC a veces pueden tener un sistema de nombres similar al de los dispositivos SATA (/dev/sdN). En algunos casos, las tarjetas SD o MMC pueden tener nombres como /dev/mmcblk0p1, donde la parte mmcblkX del nombre se refiere al dispositivo de almacenamiento y la parte pY del nombre se refiere al número de partición en ese dispositivo.

Una lista ampliada del archivo de dispositivo /dev/sda1 en la máquina host revela el tipo de archivo b, que significa un dispositivo de bloque:

[user@host ~]$ ls -l /dev/sda1
brw-rw----. 1 root disk 8, 1 Feb 22 08:00 /dev/sda1
Volúmenes lógicos
Otra manera de organizar discos y particiones es mediante la gestión de volúmenes lógicos (LVM). Con LVM, es posible agregar dispositivos de bloque en un grupo de volúmenes. El espacio en disco en el grupo de volúmenes se divide en volúmenes lógicos, que son el equivalente funcional de una partición que reside en un disco físico.

El sistema LVM asigna nombres a los grupos de volúmenes y volúmenes lógicos en el momento de la creación. LVM crea un directorio en el directorio /dev, que coincide con el nombre del grupo y, luego, crea un enlace simbólico dentro de ese nuevo directorio con el mismo nombre que el volumen lógico. Ese archivo de volumen lógico está disponible para ser montado. Por ejemplo, cuando hay un grupo de volúmenes myvg y el volumen lógico mylv están presentes, la ruta completa al volumen lógico es el archivo /dev/myvg/mylv.

Nota
El nombre del dispositivo de volumen lógico mencionado anteriormente se implementa como un enlace simbólico al archivo de dispositivo usado para acceder a este, que puede variar entre los arranques. Hay otra forma de nombre de dispositivo de volumen lógico vinculado desde archivos en el directorio /dev/mapper, que se usan a menudo como enlaces simbólicos al archivo del dispositivo.

Examen de sistemas de archivos
Use el comando df para mostrar una descripción general de los dispositivos del sistema de archivos locales y remotos, que incluye el espacio total en disco, el espacio en disco usado, el espacio libre en disco y el porcentaje de todo el espacio en disco.

En el siguiente ejemplo, se muestran los sistemas de archivos y los puntos de montaje en la máquina host:

[user@host ~]$ df
Filesystem     1K-blocks    Used Available Use% Mounted on
devtmpfs          912584       0    912584   0% /dev
tmpfs             936516       0    936516   0% /dev/shm
tmpfs             936516   16812    919704   2% /run
tmpfs             936516       0    936516   0% /sys/fs/cgroup
/dev/vda3        8377344 1411332   6966012  17% /
/dev/vda1        1038336  169896    868440  17% /boot
tmpfs             187300       0    187300   0% /run/user/1000
La partición muestra que hay dos sistemas de archivos físicos montados en los directorios / y /boot que comúnmente existen en las máquinas virtuales. Los dispositivos tmpfs y devtmpfs son sistemas de archivos en la memoria del sistema. Todos los archivos que se escriben en el sistema de archivos tmpfs o devtmpfs desaparecen después de reiniciar el sistema.

El comando df tiene las opciones -h o -H legibles para mejorar la legibilidad de los tamaños de los resultados. La opción -h informa en KiB (210), MiB (220) o GiB (230), mientras que la opción -H informa en unidades SI: KB (103), MB (106) o GB (109). Los fabricantes de discos duros normalmente usan las unidades SI cuando anuncian sus productos.

Vea los sistemas de archivos en la máquina host con todas las unidades convertidas a formato legible:

[user@host ~]$ df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        892M     0  892M   0% /dev
tmpfs           915M     0  915M   0% /dev/shm
tmpfs           915M   17M  899M   2% /run
tmpfs           915M     0  915M   0% /sys/fs/cgroup
/dev/vda3       8.0G  1.4G  6.7G  17% /
/dev/vda1      1014M  166M  849M  17% /boot
tmpfs           183M     0  183M   0% /run/user/1000
Use el comando du para obtener un desglose detallado del uso del disco en un árbol de directorio específico. De manera predeterminada, el comando muestra de manera recursiva el tamaño de todos los archivos y subdirectorios en el directorio de trabajo actual mediante unidades de 1024 bytes. Para que la salida sea más fácil de leer, puede agregar las opciones -h o -H con el fin de mostrar los tamaños en un formato legible para los humanos, que es similar al comando df.

En el siguiente ejemplo, se muestra cómo visualizar el informe sobre el uso del disco en formato legible para el directorio /usr/share:

[root@host ~]# du -h /usr/share
...output omitted...
176K  /usr/share/smartmontools
184K  /usr/share/nano
8.0K  /usr/share/cmake/bash-completion
8.0K  /usr/share/cmake
369M  /usr/share
A fin de mostrar solo un resumen del uso total del disco para un archivo o directorio, agregue la opción -s al comando du. También puede proporcionar varios directorios como argumentos para el comando.

[root@host ~]# du -sh /etc /boot /var
23M     /etc
170M    /boot
133M    /var