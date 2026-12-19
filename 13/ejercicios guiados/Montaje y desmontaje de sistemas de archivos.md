Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start fs-mount
Instrucciones

Los nombres de los dispositivos están determinados por tipo de bus y orden de detección durante el arranque. Los nombres de sus dispositivos pueden variar según su hardware. Por ejemplo, un disco de bus SCSI o SATA puede denominarse /dev/sda, mientras que un disco Virtio típico en una plataforma KVM se denomina /dev/vda. En su sistema, ubique el segundo dispositivo de bloque y reemplace el marcador de posición /dev/vdb1 en este ejercicio si es diferente.

Inicie sesión en la máquina servera con el usuario student y cambie al usuario root.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Se ha agregado una nueva partición con un sistema de archivos al disco /dev/vdb en la máquina servera. Monte la partición disponible recientemente mediante UUID en el punto de montaje /mnt/part1.

Cree el directorio /mnt/part1.

[root@servera ~]# mkdir /mnt/part1
Consulte el UUID del sistema de archivos de la partición /dev/vdb1.

[root@servera ~]# lsblk -fp /dev/vdb
NAME        FSTYPE LABEL UUID                                 MOUNTPOINT
/dev/vdb
└─/dev/vdb1 xfs          a04c511a-b805-4ec2-981f-42d190fc9a65
Monte el sistema de archivos mediante el uso del UUID en el directorio /mnt/part1. Use el UUID del sistema de archivos /dev/vdb1 de la salida de comando anterior.

[root@servera ~]# mount \
UUID="a04c511a-b805-4ec2-981f-42d190fc9a65" /mnt/part1
Verifique que la partición /dev/vdb1 esté montada en el directorio /mnt/part1.

[root@servera ~]# lsblk -fp /dev/vdb
NAME        FSTYPE LABEL UUID                                 MOUNTPOINT
/dev/vdb
└─/dev/vdb1 xfs          a04c511a-b805-4ec2-981f-42d190fc9a65 /mnt/part1
Cambie al directorio /mnt/part1 y cree el testdir subdirectorio. Cree el archivo /mnt/part1/testdir/newmount.

Cambie al directorio /mnt/part1.

[root@servera ~]# cd /mnt/part1
Cree el directorio /mnt/part1/testdir.

[root@servera part1]# mkdir testdir
Cree el archivo /mnt/part1/testdir/newmount.

[root@servera part1]# touch testdir/newmount
Desmonte el sistema de archivos montado en el directorio /mnt/part1.

Desmonte el directorio /mnt/part1 cuando la shell está en el directorio /mnt/part1. El comando umount no puede desmontar el dispositivo.

[root@servera part1]# umount /mnt/part1
umount: /mnt/part1: target is busy.
Cambie el directorio actual en la shell al directorio /root.

[root@servera part1]# cd
[root@servera ~]#
Desmonte el directorio /mnt/part1.

[root@servera ~]# umount /mnt/part1
Regrese a la máquina workstation con el usuario student.

[root@servera ~]# exit
logout
[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish fs-mount