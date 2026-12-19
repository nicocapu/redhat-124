Archivos de configuración de conexión
A partir de Red Hat Enterprise Linux 8, las configuraciones de red se almacenan en el directorio /etc/NetworkManager/system-connections/. Esta nueva ubicación de configuración usa el formato de archivo de claves en lugar del formato ifcfg. Sin embargo, las configuraciones almacenadas anteriormente en /etc/sysconfig/network-scripts/ continúan funcionando. El directorio /etc/NetworkManager/system-connections/ almacena cualquier cambio con el comando nmcli con mod name.

Formato de archivo de claves
NetworkManager usa el formato de clave de estilo INI para almacenar perfiles de conexión de red. Los pares de claves-valores almacenan configuraciones como secciones (grupos). Cada par de clave/valor de configuración en la sección es una de las propiedades enumeradas en la especificación de configuración. Este archivo de configuración almacena la mayoría de las configuraciones en el mismo formato que el formato de estilo INI. Por ejemplo, escribir direcciones IP como 192.168.0.1/24 es más fácil de leer que como matrices de números enteros.

Si bien la forma recomendada de gestionar perfiles es con el comando nmcli, los usuarios aún pueden crear o modificar manualmente los archivos de configuración. Después de editar el archivo de configuración, ejecute el comando nmcli con reload para informar a NetworkManager acerca de estos cambios.

Tabla 11.7. Comparación de la configuración de NetworkManager y el archivo de formato de archivo de claves

nmcli con mod	*.nmconnection archivo	Efecto
ipv4.method manual	
[ipv4]

method=manual

Las direcciones IPv4 se configuran de manera estática.
ipv4.method auto	
[ipv4]

method=auto

Busque parámetros de configuración de un servidor DHCPv4. Muestra direcciones estáticas solo cuando tiene información de DHCPv4.
ipv4.addresses 192.0.2.1/24	
[ipv4]

address1=192.0.2.1/24

Establezca direcciones IPv4 estáticas y prefijos de red. Para más de una dirección de conexión, la tecla address2 define la segunda dirección y la clave address3 define la tercera dirección.
ipv4.gateway 192.0.2.254	
[ipv4]

gateway=192.0.2.254

Establezca la puerta de enlace predeterminada.
ipv4.dns 8.8.8.8	
[ipv4]

dns=8.8.8.8

Modifique /etc/resolv.conf para que use este nombre de servidor.
ipv4.dns-search example.com	
[ipv4]

dns-search=example.com

Modifique /etc/resolv.conf para que use este dominio en la directiva search.
ipv4.ignore-auto-dns true	
[ipv4]

ignore-auto-dns=true

Omita información del servidor DNS obtenida del servidor DHCP.
ipv6.method manual	
[ipv6]

method=manual

Las direcciones IPv6 se configuran de manera estática.
ipv6.method auto	
[ipv6]

method=auto

Configure los parámetros de red con SLAAC a partir de anuncios del enrutador.
ipv6.method dhcp	
[ipv6]

method=dhcp

Configure los parámetros de red con DHCPv6, pero no con SLAAC.
ipv6.addresses 2001:db8::a/64	
[ipv6]

address1=2001:db8::a/64

Establezca direcciones IPv6 estáticas y prefijos de red. Al usar más de una dirección para una conexión, la tecla address2 define la segunda dirección y la tecla address3 define la tercera dirección.
ipv6.gateway 2001:db8::1	
[ipv6]

gateway=2001:db8::1

Establezca la puerta de enlace predeterminada.
ipv6.dns fde2:6494:1e09:2::d	
[ipv6]

dns=fde2:6494:1e09:2::d

Modifique /etc/resolv.conf para que use este nombre de servidor. Igual que IPv4.
ipv6.dns-search example.com	
[ipv6]

dns-search=example.com

Modifique /etc/resolv.conf para que use este dominio en la directiva search.
ipv6.ignore-auto-dns true	
[ipv6]

ignore-auto-dns=true

Omita información del servidor DNS obtenida del servidor DHCP.
connection.autoconnect yes	
[connection]

autoconnect=true

Activa automáticamente esta conexión durante el arranque.
connection.id ens3	
[connection]

id=Main eth0

El nombre de esta conexión.
connection.interface-name ens3	
[connection]

interface-name=ens3

La conexión se limita a la interfaz de red con este nombre.
802-3-ethernet.mac-address …​	
[802-3-ethernet]

mac-address=

La conexión se limita a la interfaz de red con esta dirección MAC.

Modificación de la configuración de red
También puede configurar la red editando directamente los archivos de configuración de conexión. Los archivos de configuración de conexión controlan las interfaces de software para dispositivos de red individuales. En general, estos archivos se denominan /etc/NetworkManager/system-connections/name.nmconnection, donde name se refiere al nombre del dispositivo o a la conexión que controla el archivo de configuración.

Según el propósito del perfil de conexión, NetworkManager usa los siguientes directorios para almacenar los archivos de configuración:

El directorio /etc/NetworkManager/system-connections/ almacena perfiles persistentes que el usuario creó y editó. NetworkManager los copia automáticamente en el directorio /etc/NetworkManager/system-connections/.

El directorio /run/NetworkManager/system-connections/ almacena perfiles temporales, que se eliminan automáticamente cuando reinicia el sistema.

El directorio /usr/lib/NetworkManager/system-connections/ almacena perfiles inmutables implementados previamente. Cuando edita un perfil de este tipo con la API de NetworkManager, NetworkManager copia este perfil en el almacenamiento persistente o temporal.

Contenido del archivo de configuración de muestra para la configuración de IPv4 estática:

[connection]
id=Main eth0
uuid=27afa607-ee36-43f0-b8c3-9d245cdc4bb3
type=802-3-ethernet
autoconnect=true

[ipv4]
method=manual

[802-3-ethernet]
mac-address=00:23:5a:47:1f:71
Tabla 11.8. Opciones de configuración IPv4 para el formato de archivo clave

Estática	Dinámica	Cualquiera de las opciones
[ipv4]

address1=172.25.0.10/24

gateway=172.25.0.254

dns=172.25.254.254

method=auto	
[connection]

interface-name=ens3

id=Main eth0

autoconnect=true

uuid=f3e8(…​)ad3e

type=ethernet


Después de modificar los archivos de configuración, ejecute el comando nmcli con reload para que NetworkManager cargue los cambios de configuración. Si la variable autoconnect se establece en false en el perfil de conexión, active la conexión manualmente.

[root@host ~]# nmcli con reload
[root@host ~]# nmcli con up "static-ens3"