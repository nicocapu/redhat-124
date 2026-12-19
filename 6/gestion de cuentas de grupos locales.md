groupadd: este comando crea grupos

el rango de los GID se encuentra en /etc/login.defs.

groupadd -g: especifica un GID para que el grupo use
groupadd -r: crea grupos del sistema

ejemplo:
[root@host ~]# groupadd -r group02
[root@host ~]# tail /etc/group
...output omitted...
group01:x:10000:
group02:x:988:

# modificacion de grupos existentes desde la linea de comandos
groupmod: cambia las propiedades de un grupo existente
groupmod -n: especifica un nuevo nombre para el grupo

ejemplo:
[root@host ~]# groupmod -n group0022 group02
[root@host ~]# tail /etc/group
...output omitted...
group0022:x:988:

groupmod -g: especifica un nuevo GID

ejemplo: [root@host ~]# groupmod -g 20000 group0022
[root@host ~]# tail /etc/group
...output omitted...
group0022:x:20000:

tenga en cuenta que GID se modifica desde 20.000 hasta 998

# eliminacion de grupos desde linea de comandos

groupdel: elimina grupos

ejemplo:
[root@host ~]# groupdel group0022

# cambio de membresia de grupos desde la linea de comandos

usermod -g: se utiliza para cambiar el grupo principal de un usuario

ejemplo: 
[root@host ~]# id user02
uid=1006(user02) gid=1008(user02) groups=1008(user02)
[root@host ~]# usermod -g group01 user02
[root@host ~]# id user02
uid=1006(user02) gid=10000(group01) groups=10000(group01)

usermod -aG:se utiliza para agregar un usuario a un grupo complementario

ejemplo:
[root@host ~]# id user03
uid=1007(user03) gid=1009(user03) groups=1009(user03)
[root@host ~]# usermod -aG group01 user03
[root@host ~]# id user03
uid=1007(user03) gid=1009(user03) groups=1009(user03),10000(group01)

# cambiar temporalmente su grupo principal

newgrp: se usa para cambiar su grupo primario en esta sesion de shell

ejemplo: 
[user03@host ~]# id
uid=1007(user03) gid=1009(user03) groups=1009(user03),10000(group01)
[user03@host ~]$ newgrp group01
[user03@host ~]# id
uid=1007(user03) gid=10000(group01) groups=1009(user03),10000(group01)