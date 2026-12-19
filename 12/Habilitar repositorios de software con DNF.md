Habilitación de repositorios de software de Red Hat
Los sistemas suelen tener acceso a varios repositorios de Red Hat. El comando dnf repolist all enumera todos los repositorios disponibles y sus estados:

[user@host ~]$ dnf repolist all
repo id                                repo name                status
rhel-9.0-for-x86_64-appstream-rpms     RHEL 9.0 AppStream       enabled
rhel-9.0-for-x86_64-baseos-rpms        RHEL 9.0 BaseOS          enabled
Nota
Las suscripciones a Red Hat otorgan acceso a repositorios específicos. En el pasado, los administradores necesitaban adjuntar suscripciones por sistema. Acceso a Contenido Simple (SCA) simplifica la forma en que los sistemas acceden a los repositorios. Con SCA, los sistemas pueden acceder a cualquier repositorio desde cualquier suscripción que adquiera, sin necesidad de asociar una suscripción. Puede habilitar SCA en el portal de clientes de Red Hat dentro de My Subscriptions → Subscription Allocations o en su servidor de Red Hat Satellite.

El comando dnf config-manager puede habilitar o deshabilitar los repositorios. Por ejemplo, el siguiente comando habilita el repositorio rhel-9-server-debug-rpms:

[user@host ~]$ dnf config-manager --enable rhel-9-server-debug-rpms
Las fuentes que no son de Red Hat proporcionan software a través de repositorios de terceros. Por ejemplo, Adobe proporciona parte de su software para Linux a través de repositorios DNF. En un aula Red Hat, el servidor content.example.com aloja repositorios DNF. El comando dnf puede acceder a los repositorios desde un sitio web, un servidor FTP o el sistema de archivos local.

Puede agregar un repositorio de terceros de dos maneras. Puede crear un archivo .repo en el directorio /etc/yum.repos.d/ o puede agregar una sección [repository] al archivo /etc/dnf/dnf.conf. Red Hat recomienda usar archivos .repo y reservar el archivo dnf.conf para configuraciones de repositorio adicionales. El comando dnf busca ambas ubicaciones de manera predeterminada; sin embargo, los archivos .repo tienen prioridad. Un archivo .repo contiene la URL del repositorio, un nombre, si se debe usar GPG para verificar las firmas del paquete y, en ese caso, la URL que apunta a la clave GPG de confianza.

Agregar repositorios DNF
El comando dnf config-manager también puede agregar repositorios a la máquina. El siguiente comando crea un archivo .repo mediante el uso de la URL de un repositorio existente.

[user@host ~]$ dnf config-manager \
--add-repo="https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/"
Adding repo from: https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
El archivo .repo correspondiente está visible en el directorio /etc/yum.repos.d/:

[user@host ~]$ cd /etc/yum.repos.d
[user@host yum.repos.d]$ cat \
dl.fedoraproject.org_pub_epel_9_Everything_x86_64_.repo
[dl.fedoraproject.org_pub_epel_9_Everything_x86_64_]
name=created by dnf config-manager from https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
baseurl=https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
enabled=1
El comando rpm usa claves GPG para firmar paquetes e importa claves públicas para verificar la integridad y autenticidad de los paquetes. El comando dnf usa archivos de configuración del repositorio para proporcionar las ubicaciones de las claves públicas GPG e importa las claves para verificar los paquetes. Las claves se almacenan en diversas ubicaciones en el sitio del repositorio remoto, como http://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9. Los administradores deben descargar la clave en un archivo local en lugar de que el comando dnf la recupere de una fuente externa. Por ejemplo, el siguiente archivo .repo usa el parámetro gpgkey para hacer referencia a una clave local:

[EPEL]
name=EPEL 9
baseurl=https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-9
Paquetes de configuración de RPM para repositorios locales
Algunos repositorios proporcionan un archivo de configuración y una clave pública de GPG como parte del paquete de RPM para simplificar su instalación. Puede importar la clave pública GPG con el comando rpm --import. El comando dnf install puede descargar e instalar estos paquetes RPM.

Por ejemplo, el siguiente comando importa la clave pública GPG (EPEL) RPM-GPG-KEY-EPEL-9 e instala el RPM del repositorio RHEL9 Extra Packages for Enterprise Linux (EPEL):

[user@host ~]$ rpm --import \
https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9
[user@host ~]$ dnf install \
https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
Aviso
Instale la clave GPG de RPM antes de instalar los paquetes firmados para asegurarse de que los paquetes provengan de una fuente confiable. Si la clave GPG de RPM no se importa, el comando dnf no puede instalar los paquetes firmados.

El comando dnf con la opción --nogpgcheck ignora las claves GPG que faltan, pero puede resultar en la instalación de paquetes comprometidos o falsificados.

Los archivos .repo suelen enumeran varias referencias de repositorio en un solo archivo. Cada referencia de repositorio comienza con un nombre de una sola palabra entre corchetes.

[user@host ~]$ cat /etc/yum.repos.d/epel.repo
[epel]
name=Extra Packages for Enterprise Linux $releasever - $basearch
#baseurl=https://download.example/pub/epel/$releasever/Everything/$basearch/
metalink=https://mirrors.fedoraproject.org/metalink?repo=epel-$releasever&arch=$basearch&infra=$infra&content=$contentdir
enabled=1
gpgcheck=1
countme=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-$releasever
...output omitted...
[epel-source]
name=Extra Packages for Enterprise Linux $releasever - $basearch - Source
#baseurl=https://download.example/pub/epel/$releasever/Everything/source/tree/
metalink=https://mirrors.fedoraproject.org/metalink?repo=epel-source-$releasever&arch=$basearch&infra=$infra&content=$contentdir
enabled=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-$releasever
gpgcheck=1
Para definir un repositorio, pero no buscarlo de forma predeterminada, inserte el parámetro enabled=0. Si bien el comando dnf config-manager habilita y deshabilita los repositorios de manera persistente, el comando dnf con las opciones --enablerepo=PATTERN y --disablerepo=PATTERN habilitan y deshabilitan los repositorios temporalmente mientras se ejecuta el comando.