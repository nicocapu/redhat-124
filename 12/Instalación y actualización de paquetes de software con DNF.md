Gestión de paquetes de software con DNF
DNF (Dandified YUM) reemplazó a YUM como administrador de paquetes en Red Hat Enterprise Linux 9. Funcionalmente, los comandos DNF son los mismos que los comandos YUM. Por razones de compatibilidad, los comandos YUM aún existen como enlaces simbólicos a DNF:

[user@host ~]$ ls -l /bin/ | grep yum | awk '{print $9 " " $10 " " $11}'
yum -> dnf-3
yum-builddep -> /usr/libexec/dnf-utils
yum-config-manager -> /usr/libexec/dnf-utils
yum-debug-dump -> /usr/libexec/dnf-utils
yum-debug-restore -> /usr/libexec/dnf-utils
yumdownloader -> /usr/libexec/dnf-utils
yum-groups-manager -> /usr/libexec/dnf-utils
En este curso, trabajará con el comando dnf. Es posible que parte de la documentación haga referencia al comando yum, pero los archivos son el mismo comando vinculado.

El comando de bajo nivel rpm se puede usar para instalar paquetes, pero no está diseñado para trabajar con repositorios de paquetes o para resolver dependencias de múltiples fuentes automáticamente.

DNF mejora la instalación y las actualizaciones de software basadas en RPM. Con el comando dnf, puede instalar, actualizar, eliminar y obtener información sobre los paquetes de software y sus dependencias. Puede obtener un historial de transacciones y trabajar con múltiples repositorios de software de Red Hat y terceros.

Buscar software con DNF
El comando dnf help muestra información sobre el uso. El comando dnf list muestra los paquetes instalados y aquellos disponibles.

[user@host ~]$ dnf list 'http*'
Available Packages
http-parser.i686               2.9.4-6.el9    rhel-9.0-for-x86_64-appstream-rpms
http-parser.x86_64             2.9.4-6.el9    rhel-9.0-for-x86_64-appstream-rpms
httpcomponents-client.noarch   4.5.13-2.el9   rhel-9.0-for-x86_64-appstream-rpms
httpcomponents-core.noarch     4.4.13-6.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd.x86_64                   2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-devel.x86_64             2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-filesystem.noarch        2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-manual.noarch            2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-tools.x86_64             2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
El comando dnf search KEYWORD enumera paquetes por palabras claves que se encuentran en los campos de nombre y resumen solamente. Para buscar paquetes que contienen "servidor web" en los campos nombre, resumen y descripción, use search all:

[user@host ~]$ dnf search all 'web server'
================== Summary & Description Matched: web server ===================
nginx.x86_64 : A high performance web server and reverse proxy server
pcp-pmda-weblog.x86_64 : Performance Co-Pilot (PCP) metrics from web server logs
========================= Summary Matched: web server ==========================
libcurl.x86_64 : A library for getting files from web servers
libcurl.i686 : A library for getting files from web servers
======================= Description Matched: web server ========================
freeradius.x86_64 : High-performance and highly configurable free RADIUS server
git-instaweb.noarch : Repository browser in gitweb
http-parser.i686 : HTTP request/response parser for C
http-parser.x86_64 : HTTP request/response parser for C
httpd.x86_64 : Apache HTTP Server
mod_auth_openidc.x86_64 : OpenID Connect auth module for Apache HTTP Server
mod_jk.x86_64 : Tomcat mod_jk connector for Apache
mod_security.x86_64 : Security module for the Apache HTTP Server
varnish.i686 : High-performance HTTP accelerator
varnish.x86_64 : High-performance HTTP accelerator
...output omitted...
El comando dnf info PACKAGENAME arroja información detallada sobre un paquete, que incluye el espacio en disco necesario para la instalación. Por ejemplo, el siguiente comando recupera información acerca del paquete httpd:

[user@host ~]$ dnf info httpd
Available Packages
Name         : httpd
Version      : 2.4.51
Release      : 5.el9
Architecture : x86_64
Size         : 1.5 M
Source       : httpd-2.4.51-5.el9.src.rpm
Repository   : rhel-9.0-for-x86_64-appstream-rpms
Summary      : Apache HTTP Server
URL          : https://httpd.apache.org/
License      : ASL 2.0
Description  : The Apache HTTP Server is a powerful, efficient, and extensible
             : web server.
El comando dnf provides PATHNAME muestra paquetes que coinciden con el nombre de ruta especificado (que a menudo, incluye caracteres comodines). Por ejemplo, el siguiente comando busca paquetes que proporcionan el directorio /var/www/html:

[user@host ~]$ dnf provides /var/www/html
httpd-filesystem-2.4.51-5.el9.noarch : The basic directory layout for the Apache HTTP Server
Repo        : rhel-9.0-for-x86_64-appstream-rpms
Matched from:
Filename    : /var/www/html
Instalar y eliminar software con DNF
El comando dnf install PACKAGENAME obtiene e instala un paquete de software junto con cualquier tipo de dependencia.

[root@host ~]# dnf install httpd
Dependencies resolved.
================================================================================
 Package          Arch   Version       Repository                          Size
================================================================================
Installing:
 httpd            x86_64 2.4.51-5.el9  rhel-9.0-for-x86_64-appstream-rpms 1.5 M
Installing dependencies:
 apr              x86_64 1.7.0-11.el9  rhel-9.0-for-x86_64-appstream-rpms 127 k
 apr-util         x86_64 1.6.1-20.el9  rhel-9.0-for-x86_64-appstream-rpms  98 k
 apr-util-bdb     x86_64 1.6.1-20.el9  rhel-9.0-for-x86_64-appstream-rpms  15 k
 httpd-filesystem noarch 2.4.51-5.el9  rhel-9.0-for-x86_64-appstream-rpms  17 k
 httpd-tools      x86_64 2.4.51-5.el9  rhel-9.0-for-x86_64-appstream-rpms  88 k
 redhat-logos-httpd
                  noarch 90.4-1.el9    rhel-9.0-for-x86_64-appstream-rpms  18 k
Installing weak dependencies:
 apr-util-openssl x86_64 1.6.1-20.el9  rhel-9.0-for-x86_64-appstream-rpms  17 k
 mod_http2        x86_64 1.15.19-2.el9 rhel-9.0-for-x86_64-appstream-rpms 153 k
 mod_lua          x86_64 2.4.51-5.el9  rhel-9.0-for-x86_64-appstream-rpms  63 k

Transaction Summary
================================================================================
Install  10 Packages

Total download size: 2.1 M
Installed size: 5.9 M
Is this ok [y/N]: y
Downloading Packages:
(1/10): apr-1.7.0-11.el9.x86_64.rpm             6.4 MB/s | 127 kB     00:00
(2/10): apr-util-bdb-1.6.1-20.el9.x86_64.rpm    625 kB/s |  15 kB     00:00
(3/10): apr-util-openssl-1.6.1-20.el9.x86_64.rp 1.9 MB/s |  17 kB     00:00
...output omitted...
Total                                            24 MB/s | 2.1 MB     00:00
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Preparing        :                                                        1/1
  Installing       : apr-1.7.0-11.el9.x86_64                               1/10
  Installing       : apr-util-bdb-1.6.1-20.el9.x86_64                      2/10
  Installing       : apr-util-openssl-1.6.1-20.el9.x86_64                  3/10
...output omitted...
Installed:
  apr-1.7.0-11.el9.x86_64              apr-util-1.6.1-20.el9.x86_64
  apr-util-bdb-1.6.1-20.el9.x86_64     apr-util-openssl-1.6.1-20.el9.x86_64
...output omitted...
Complete!
El comando dnf update PACKAGENAME obtiene e instala una versión posterior del paquete especificado, incluidas las dependencias. Generalmente, el proceso intenta preservar los archivos de configuración, pero en algunos casos, se les cambiará el nombre si el empaquetador considera que el nombre anterior no funcionará después de la actualización. Si no se especifica el PACKAGENAME, instala todas las actualizaciones relevantes.

[root@host ~]# dnf update
Dado que un kernel nuevo puede evaluarse solo mediante el inicio en ese kernel, el paquete soporta específicamente la instalación de múltiples versiones simultáneamente. Si el kernel nuevo no arranca, el kernel anterior sigue estando disponible. La ejecución del comando dnf update kernel instala el nuevo kernel. Los archivos de configuración contienen una lista de paquetes que siempre deben instalarse aunque el administrador solicite una actualización.

Use el comando dnf list kernel para enumerar todos los kernel instalados y disponibles. Para ver el kernel en funcionamiento actualmente, use el comando uname. El comando uname con la opción -r muestra solamente la versión y el lanzamiento del kernel, y el comando uname con la opción -a muestra el lanzamiento e información adicional del kernel.

[user@host ~]$ dnf list kernel
Installed Packages
kernel.x86_64                       5.14.0-70.el9                        @System
[user@host ~]$ uname -r
5.14.0-70.el9.x86_64
[user@host ~]$ uname -a
Linux workstation.lab.example.com 5.14.0-70.el9.x86_64 #1 SMP PREEMPT Thu Feb 24 19:11:22 EST 2022 x86_64 x86_64 x86_64 GNU/Linux
El comando dnf remove PACKAGENAME elimina un paquete de software instalado, incluido cualquier paquete soportado.

[root@host ~]# dnf remove httpd
Aviso
El comando dnf remove quita los paquetes enumerados y cualquier paquete que requiere que se eliminen los paquetes (y los paquetes que requieren esos paquetes, etc.). Este comando puede dar lugar a una eliminación inesperada de paquetes, por lo que debe verificar detenidamente la lista de paquetes que se quitarán.

Instalar y eliminar grupos de software con DNF
El comando dnf también representa el concepto de grupos, que son colecciones de software relacionados e instalados en forma conjunta.

En Red Hat Enterprise Linux 9, el comando dnf puede instalar dos tipos de grupos de paquetes. Los grupos regulares son colecciones de paquetes. Los grupos de entorno son colecciones de grupos regulares. Los paquetes o grupos proporcionados por estas colecciones pueden ser mandatory (deben instalarse si el grupo se instala), default (normalmente se instalan si el grupo se instala) o optional (no se instalan cuando se instala el grupo a menos que se lo solicite específicamente).

Al igual que el comando dnf list, el comando dnf group list muestra los nombres de grupos instalados y disponibles.

[user@host ~]$ dnf group list
Available Environment Groups:
   Server with GUI
   Server
   Minimal Install
...output omitted...
Available Groups:
   Legacy UNIX Compatibility
   Console Internet Tools
   Container Management
...output omitted...
Algunos grupos se instalan normalmente a través de grupos de entorno y se ocultan de manera predeterminada. Enumere los grupos ocultos con el comando dnf group list hidden.

El comando dnf group info muestra información relacionada con un grupo. Incluye una lista de nombres de paquetes obligatorios, predeterminados u opcionales.

[user@host ~]$ dnf group info "RPM Development Tools"
Group: RPM Development Tools
 Description: Tools used for building RPMs, such as rpmbuild.
 Mandatory Packages:
   redhat-rpm-config
   rpm-build
 Default Packages:
   rpmdevtools
 Optional Packages:
   rpmlint
El comando dnf group install instala un grupo que instala sus paquetes obligatorios y predeterminados, y los paquetes de los que depende.

[root@host ~]# dnf group install "RPM Development Tools"
...output omitted...
Installing Groups:
 RPM Development Tools

Transaction Summary
================================================================================
Install  19 Packages

Total download size: 4.7 M
Installed size: 15 M
Is this ok [y/N]: y
...output omitted...
Importante
A partir de Red Hat Enterprise Linux 7, el comportamiento de los grupos Yum cambió para ser tratados como objetos y monitoreados por el sistema. Si un grupo instalado se actualiza y el repositorio Yum agregó paquetes nuevos obligatorios o predeterminados al grupo, dichos paquetes nuevos se instalan en la actualización.

RHEL 6 y las versiones anteriores consideran la instalación de un grupo si todos sus paquetes obligatorios han sido instalados, si no tiene ningún paquete obligatorio o si no se instaló ningún paquete predeterminado u opcional en el grupo. En RHEL 7, un grupo se considera instalado solo si se usó yum group install para su instalación. Puede usar el comando yum group mark install GROUPNAME para marcar un grupo como instalado, y los paquetes faltantes y sus dependencias se instalan en la próxima actualización.

RHEL 6 y las versiones anteriores no tenían la forma de dos palabras de los comandos yum group. Es decir que, en RHEL 6, el comando yum grouplist existía, pero el comando equivalente en RHEL 7 y RHEL 8, el comando yum group list no.

Visualización del historial de transacciones
Todas las transacciones de instalación y eliminación se registran en el archivo /var/log/dnf.rpm.log.

[user@host ~]$ tail -5 /var/log/dnf.rpm.log
2022-03-23T16:46:43-0400 SUBDEBUG Installed: python-srpm-macros-3.9-52.el9.noarch
2022-03-23T16:46:43-0400 SUBDEBUG Installed: redhat-rpm-config-194-1.el9.noarch
2022-03-23T16:46:44-0400 SUBDEBUG Installed: elfutils-0.186-1.el9.x86_64
2022-03-23T16:46:44-0400 SUBDEBUG Installed: rpm-build-4.16.1.3-11.el9.x86_64
2022-03-23T16:46:44-0400 SUBDEBUG Installed: rpmdevtools-9.5-1.el9.noarch
El comando dnf history muestra un resumen de transacciones de instalación y eliminación.

[root@host ~]# dnf history
ID     | Command line              | Date and time    | Action(s)      | Altered
--------------------------------------------------------------------------------
     7 | group install RPM Develop | 2022-03-23 16:46 | Install        |   20
     6 | install httpd             | 2022-03-23 16:21 | Install        |   10 EE
     5 | history undo 4            | 2022-03-23 15:04 | Removed        |   20
     4 | group install RPM Develop | 2022-03-23 15:03 | Install        |   20
     3 |                           | 2022-03-04 03:36 | Install        |    5
     2 |                           | 2022-03-04 03:33 | Install        |  767 EE
     1 | -y install patch ansible- | 2022-03-04 03:31 | Install        |   80
El comando dnf history undo invierte una transacción.

[root@host ~]# dnf history undo 6
...output omitted...
Removing:
 apr-util-openssl x86_64 1.6.1-20.el9 @rhel-9.0-for-x86_64-appstream-rpms  24 k
 httpd            x86_64 2.4.51-5.el9 @rhel-9.0-for-x86_64-appstream-rpms 4.7 M
...output omitted...
Resumen de los comandos DNF
Los paquetes pueden ubicarse, instalarse, actualizarse y eliminarse por nombre o por grupos de paquetes.

Tarea:	Comando:
Enumerar paquetes instalados y disponibles por nombre.	dnf list [NAME-PATTERN]
Enumerar grupos instalados y disponibles.	dnf group list
Buscar un paquete por palabra clave.	dnf search KEYWORD
Mostrar detalles de un paquete.	dnf info PACKAGENAME
Instalar un paquete.	dnf install PACKAGENAME
Instalar un grupo de paquetes.	dnf group install GROUPNAME
Actualizar todos los paquetes.	dnf update
Eliminar un paquete.	dnf remove PACKAGENAME
Mostrar historial de transacciones.	dnf history
Gestión de flujos de módulos de paquete con DNF
Tradicionalmente, administrar versiones alternativas del paquete de software de una aplicación y sus paquetes relacionados significaba mantener diferentes repositorios para cada versión. Para los desarrolladores que querían la última versión de una aplicación y los administradores que querían la versión más estable de la aplicación, se obtuvo como resultado una situación tediosa de gestionar. Red Hat simplifica este proceso mediante el uso de una tecnología denominada modularidad. Con la modularidad, un solo repositorio puede alojar varias versiones del paquete de una aplicación y sus dependencias.

Introducción a BaseOS y Application Stream
Red Hat Enterprise Linux 9 distribuye el contenido a través de dos repositorios de software principales: BaseOS y Application Stream (AppStream).

El repositorio de BaseOS proporciona el contenido del sistema operativo central para Red Hat Enterprise Linux como paquetes RPM. Los componentes de BaseOS tienen el mismo ciclo de vida que el contenido de versiones anteriores de Red Hat Enterprise Linux. El repositorio de Application Stream proporciona contenido con distintos ciclos de vida como módulos y paquetes tradicionales.

Application Stream contiene las partes necesarias del sistema, así como una amplia gama de aplicaciones previamente disponibles como parte de Red Hat Software Collections y otros productos y programas. Cada Application Stream tiene un ciclo de vida que es el mismo que Red Hat Enterprise Linux 9 o inferior.

Tanto BaseOS como AppStream son partes necesarias de un sistema Red Hat Enterprise Linux 9.

El repositorio de Application Stream, contiene dos tipos de contenido: módulos y paquetes RPM tradicionales. Un módulo describe un conjunto de paquetes RPM que están relacionados. Los módulos pueden contener varios flujos para que haya varias versiones de aplicaciones disponibles para la instalación. Al habilitar un module stream, el sistema tiene acceso a los paquetes RPM dentro de ese module stream. Normalmente, los módulos se organizan en torno a una versión específica de una aplicación de software o lenguaje de programación. Un módulo típico contiene paquetes con una aplicación, paquetes con las librerías de dependencia específica de la aplicación, paquetes con documentación para la aplicación y paquetes con utilidades auxiliares.

Importante
Red Hat Enterprise Linux 9.0 se envía sin módulos. Las versiones futuras de RHEL 9 pueden incluir contenido adicional y versiones de software posteriores como módulos. Además, a partir de RHEL 9, debe especificar manualmente los flujos de módulos predeterminados, ya que ya no están definidos de forma predeterminada. Puede definir flujos de módulos predeterminados con archivos de configuración en el directorio /etc/dnf/modules.defaults.d/.

Flujos de módulos
Cada módulo tiene uno o más flujos de módulos, que contienen diferentes versiones del contenido. Cada uno de los flujos recibe actualizaciones de forma independiente. Piense en el module stream como un repositorio virtual en el repositorio físico del flujo de aplicaciones.

Para cada módulo, solo puede habilitarse uno de sus flujos, y este flujo proporciona sus paquetes.

Perfiles de módulos
Cada módulo puede tener uno o más perfiles. Un perfil es una lista de paquetes que puede instalar juntos para un determinado caso de uso, por ejemplo, para un servidor, cliente, desarrollo, instalación mínima u otro.

La instalación de un perfil de módulo particular simplemente instala un conjunto particular de paquetes desde el module stream. Posteriormente puede instalar o desinstalar paquetes normalmente. Si no especifica un perfil, el módulo instalará su perfil predeterminado.

Gestión de módulos con DNF
Red Hat Enterprise Linux 9 admite características modulares de Application Stream. Para manejar el contenido modular, puede usar el comando dnf module. De lo contrario, el comando dnf funciona con módulos similares a los paquetes regulares.

Consulte la siguiente lista para ver algunos comandos importantes para gestionar módulos:

dnf module list : enumera los módulos disponibles con el nombre del módulo, el flujo, los perfiles y un resumen.

dnf module list module-name : enumera los flujos de módulos para un módulo específico y recupera su estado.

dnf module info module-name : muestra los detalles de un módulo, incluidos los perfiles disponibles y una lista de los paquetes que instala el módulo. La ejecución del comando dnf module info sin especificar un module stream enumera los paquetes que se instalan desde el perfil y el flujo predeterminados. Use el formato module-name:stream para ver un flujo de módulos específico. Agregue la opción --profile para mostrar información sobre los paquetes instalados por cada uno de los perfiles del módulo.

dnf module provides package : muestra qué módulo proporciona un paquete específico.