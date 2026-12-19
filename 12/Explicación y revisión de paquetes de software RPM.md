Paquetes de software y RPM
El RPM Package Manager, originalmente desarrollado por Red Hat, ofrece una manera estándar de colocar software en paquetes para su distribución. Administrar software en forma de paquetes RPM es mucho más sencillo que trabajar con un software que simplemente se extrajo a un sistema de archivos desde un archivo. Con los paquetes RPM, los administradores pueden realizar un seguimiento de los archivos que instala el paquete de software, los archivos que el paquete de software elimina si lo desinstala y verifica para garantizar que los paquetes de soporte estén presentes cuando lo instala. La información sobre los paquetes instalados se almacena en una base de datos de RPM local en su sistema. Red Hat proporciona todo el software para Red Hat Enterprise Linux como un paquete RPM.

Los nombres de los archivos del paquete RPM constan de cuatro elementos (más el sufijo .rpm) name-version-release.architecture:


Figura 12.5: Elementos de nombre de archivo RPM
NAME es una o más palabras que describen el contenido (coreutils).

VERSION es el número de versión del software original (8.32).

RELEASE es el número de lanzamiento del paquete que se basa en la versión y que es definido por el empaquetador, que es posible que no sea el desarrollador del software original (31.el9).

ARCH es la arquitectura del procesador en la que se compila el paquete para su ejecución. El valor x86_64 indica que este paquete está creado para la versión de 64 bits del conjunto de instrucciones x86 (a diferencia de aarch64 para ARM de 64 bits, y así sucesivamente).

Los paquetes RPM a menudo se descargan de repositorios. Un repositorio es una ubicación central para almacenar y mantener paquetes de software RPM.

Solo necesita el nombre del paquete para instalar los paquetes RPM desde los repositorios.

Si existen varias versiones, RPM Package Manager instala el paquete con el número de versión más alto.

Si existen varias versiones de una sola versión, RPM Package Manager instala el paquete con el número de versión más alto.

Cada paquete RPM es un archivo con los siguientes componentes:

Los archivos que el paquete instala en su sistema.

Información sobre el paquete (metadatos), como el nombre, la versión, el lanzamiento y la arquitectura; un resumen y una descripción del paquete; determinación de si se necesita instalar otros paquetes; licencias; un registro de cambio del paquete; y otros detalles.

Scripts que pueden ejecutarse al instalar, actualizar o eliminar el paquete. Scripts que pueden ejecutarse al instalar, actualizar o eliminar otros paquetes.

Por lo general, los proveedores de software firman digitalmente paquetes RPM con claves GPG (GNU Privacy Guard). (Red Hat firma digitalmente todos los paquetes que lanza). El sistema RPM verifica la integridad del paquete al confirmar que el paquete está firmado con la clave GPG apropiada. El sistema RPM rechaza la instalación de un paquete si la firma GPG no coincide.

Actualización de software con paquetes RPM
Red Hat genera un paquete RPM completo para actualizar el software. Un administrador que instala ese paquete obtiene solo la versión más reciente del paquete. No necesita instalar una versión anterior de un paquete para parchearlo. Para actualizar el software, RPM elimina la versión anterior del paquete e instala la versión más reciente. Las actualizaciones generalmente conservan los archivos de configuración, pero el empaquetador de la nueva versión define el comportamiento exacto.

Por lo general, solo se instala una versión de un paquete a la vez. Si un paquete se crea con nombres de archivo que no entran en conflicto, puede instalar varias versiones. El paquete kernel es un ejemplo de instalación de varias versiones de paquetes. Debido a que prueba un nuevo kernel solo arrancando en ese kernel, el paquete está diseñado para permitir la instalación de varias versiones. Si el nuevo kernel no arranca, puede volver al kernel anterior.

Análisis de los paquetes RPM
La utilidad rpm es una herramienta de nivel bajo que puede recuperar información acerca del contenido de los archivos de paquete y los paquetes instalados. De forma predeterminada, la herramienta obtiene información de una base de datos local de los paquetes instalados. Use el comando rpm con la opción -p para obtener información acerca de un archivo de paquete descargado pero desinstalado. Use esta opción para inspeccionar el contenido del paquete antes de la instalación.

Recuperar información general sobre paquetes instalados:

rpm -qa : enumera todos los paquetes instalados.

rpm -qf FILENAME : determina qué paquete proporciona el FILENAME.

[user@host ~]$ rpm -qf /etc/yum.repos.d
redhat-release-9.1-1.0.el9.x86_64
Obtener información general sobre paquetes específicos:

rpm -q : enumerar la versión del paquete instalada actualmente.

[user@host ~]$ rpm -q dnf
dnf-4.10.0-4.el9.noarch
rpm -qi : brinda información detallada sobre un paquete.

rpm -ql : enumera los archivos instalados con el paquete.

[user@host ~]$ rpm -ql dnf
/usr/bin/dnf
/usr/lib/systemd/system/dnf-makecache.service
/usr/lib/systemd/system/dnf-makecache.timer
/usr/share/bash-completion
/usr/share/bash-completion/completions
/usr/share/bash-completion/completions/dnf
...output omitted...
rpm -qc : enumera los archivos de configuración instalados con el paquete.

[user@host ~]$ rpm -qc openssh-clients
/etc/ssh/ssh_config
/etc/ssh/ssh_config.d/50-redhat.conf
rpm -qd : enumera los archivos de documentación instalados con el paquete.

[user@host ~]$ rpm -qd openssh-clients
/usr/share/man/man1/scp.1.gz
/usr/share/man/man1/sftp.1.gz
/usr/share/man/man1/ssh-add.1.gz
/usr/share/man/man1/ssh-agent.1.gz
...output omitted...
rpm -q --scripts : enumera los scripts de shell que se ejecutan antes o después de que se instaló o se eliminó el paquete.

[user@host ~]$ rpm -q --scripts openssh-server
preinstall scriptlet (using /bin/sh):
getent group sshd >/dev/null || groupadd -g 74 -r sshd || :
getent passwd sshd >/dev/null || \
  useradd -c "Privilege-separated SSH" -u 74 -g sshd \
  -s /sbin/nologin -r -d /usr/share/empty.sshd sshd 2> /dev/null || :
postinstall scriptlet (using /bin/sh):

if [ $1 -eq 1 ] && [ -x "/usr/lib/systemd/systemd-update-helper" ]; then
    # Initial installation
    /usr/lib/systemd/systemd-update-helper install-system-units sshd.service sshd.socket || :
fi
...output omitted...
rpm -q --changelog : enumera la información de registro de cambios para el paquete.

[user@host ~]$ rpm -q --changelog audit
* Tue Feb 22 2022 Sergio Correia <scorreia@redhat.com> - 3.0.7-101
- Adjust sample-rules dir permissions
  Resolves: rhbz#2054432 - /usr/share/audit/sample-rules is no longer readable by non-root users

* Tue Jan 25 2022 Sergio Correia <scorreia@redhat.com> - 3.0.7-100
- New upstream release, 3.0.7
  Resolves: rhbz#2019929 - capability=unknown-capability(39) in audit messages
...output omitted...
Consulta de archivos de paquete local:

rpm -qlp : enumera los archivos instalados con el paquete local.

[user@host ~]$ ls -l podman-4.0.0-6.el9.x86_64.rpm
-rw-r--r--. 1 student student 13755101 Mar 22 11:35 podman-4.0.0-6.el9.x86_64.rpm2637-15.el9.x86_64.rpm
[user@host ~]$ rpm -qlp podman-4.0.0-6.el9.x86_64.rpm
/etc/cni/net.d
/etc/cni/net.d/87-podman-bridge.conflist
/usr/bin/podman
...output omitted...
Instalación de paquetes RPM
Use el comando rpm para instalar un paquete RPM que ha descargado en su directorio local.

[root@host ~]# rpm -ivh podman-4.0.0-6.el9.x86_64.rpm
Verifying...                          ################################# [100%]
Preparing...                          ################################# [100%]
Updating / installing...
        podman-2:4.0.0-6              ################################# [100%]
Aviso
Tenga cuidado al instalar paquetes de terceros, no solo por el software que pueden instalar, sino también porque el paquete RPM puede incluir scripts arbitrarios que se ejecutan con el usuario root durante el proceso de instalación.

Extracción de los paquetes RPM
Use el comando rpm2cpio para extraer archivos de un archivo de paquete RPM sin instalar el paquete.

El comando rpm2cpio convierte un paquete RPM en un archivo cpio. Una vez que el paquete RPM se convierte en un archivo cpio, el comando cpio puede extraer una lista de archivos.

Use el comando cpio con la opción -i para extraer archivos de la entrada estándar. Use la opción -d para crear subdirectorios según sea necesario a partir del directorio de trabajo actual. Use la opción -v para obtener resultados detallados.

[user@host tmp-extract]$ rpm2cpio httpd-2.4.51-7.el9_0.x86_64.rpm | cpio -idv
./etc/httpd/conf
./etc/httpd/conf.d/autoindex.conf
./etc/httpd/conf.d/userdir.conf
./etc/httpd/conf.d/welcome.conf
./etc/httpd/conf.modules.d
./etc/httpd/conf.modules.d/00-base.conf
./etc/httpd/conf.modules.d/00-dav.conf
./etc/httpd/conf.modules.d/00-mpm.conf
./etc/httpd/conf.modules.d/00-optional.conf
./etc/httpd/conf.modules.d/00-proxy.conf
./etc/httpd/conf.modules.d/00-systemd.conf
./etc/httpd/conf.modules.d/01-cgi.conf
./etc/httpd/conf.modules.d/README
./etc/httpd/conf/httpd.conf
...output omitted...
9774 blocks
[user@host tmp-extract]$ ls -l
total 1552
drwxr-xr-x. 5 user user       55 Feb  3 15:06 etc
-rw-r--r--. 1 user user  1588633 Feb  3 15:06 httpd-2.4.51-7.el9_0.x86_64.rpm
drwxr-xr-x. 3 user user       19 Feb  3 15:06 run
drwxr-xr-x. 7 user user       70 Feb  3 15:06 usr
drwxr-xr-x. 5 user user       41 Feb  3 15:06 var
Extraiga archivos individuales mediante la especificación de la ruta del archivo:

[user@host ~]$ rpm2cpio httpd-2.4.51-7.el9_0.x86_64.rpm | cpio -id "*/etc/httpd/conf/httpd.conf"
9774 blocks
[user@host ~]$ ls etc/httpd/conf/
httpd.conf
Use los comandos rpm2cpio y cpio -t para enumerar los archivos en el paquete RPM. Use la opción -v del comando cpio para obtener resultados detallados.

[student@servera ~]$ rpm2cpio httpd-2.4.51-7.el9_0.x86_64.rpm | cpio -tv
drwxr-xr-x   1 root     root            0 Mar 21  2022 ./etc/httpd/conf
-rw-r--r--   1 root     root         2893 Mar 21  2022 ./etc/httpd/conf.d/autoindex.conf
-rw-r--r--   1 root     root         1252 Mar 21  2022 ./etc/httpd/conf.d/userdir.conf
-rw-r--r--   1 root     root          653 Mar 21  2022 ./etc/httpd/conf.d/welcome.conf
drwxr-xr-x   1 root     root            0 Mar 21  2022 ./etc/httpd/conf.modules.d
-rw-r--r--   1 root     root         3372 Mar 21  2022 ./etc/httpd/conf.modules.d/00-base.conf
-rw-r--r--   1 root     root          139 Mar 21  2022 ./etc/httpd/conf.modules.d/00-dav.conf
-rw-r--r--   1 root     root          948 Mar 21  2022 ./etc/httpd/conf.modules.d/00-mpm.conf
-rw-r--r--   1 root     root          787 Mar 21  2022 ./etc/httpd/conf.modules.d/00-optional.conf
-rw-r--r--   1 root     root         1073 Mar 21  2022 ./etc/httpd/conf.modules.d/00-proxy.conf
-rw-r--r--   1 root     root           88 Mar 21  2022 ./etc/httpd/conf.modules.d/00-systemd.conf
-rw-r--r--   1 root     root          367 Mar 21  2022 ./etc/httpd/conf.modules.d/01-cgi.conf
-rw-r--r--   1 root     root          496 Mar 21  2022 ./etc/httpd/conf.modules.d/README
-rw-r--r--   1 root     root        12005 Mar 21  2022 ./etc/httpd/conf/httpd.conf
...output omitted...
9774 blocks