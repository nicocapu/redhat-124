# Modelo de red TCP/IP
El modelo de red TCP/IP es un conjunto de cuatro capas de protocolos de comunicación que describe cómo se empaquetan, se direccionan, se transmiten, se enrutan y se reciben las comunicaciones de datos entre computadoras a través de una red.

El protocolo se especifica mediante RFC 1122, Requisitos para hosts de Internet — Capas de comunicación.

A continuación se muestran las cuatro capas del modelo de red TCP/IP:

Aplicación

Cada aplicación tiene especificaciones para que los clientes y los servidores puedan comunicarse en las plataformas. Entre los protocolos comunes se incluyen SSH, HTTPS (web segura), NFS o CIFS (uso compartido de archivo) y SMTP (envío de correo electrónico).

Transporte

TCP y UDP son protocolos de transporte. TCP es una confiable comunicación orientada a la conexión, mientras que UDP es un protocolo de datagramas sin conexión. Los protocolos de aplicaciones pueden usar puertos TCP o UDP. En el archivo /etc/services, encontrará una lista de puertos conocidos y registrados.

Cuando un paquete se envía por la red, la combinación del puerto de servicio y la dirección IP forma un socket. Cada paquete tiene un socket de origen y un socket de destino. Esta información puede usarse al realizar tareas de monitoreo y filtrado del tráfico de red.

Internet

La capa de Internet, o capa de red, transporta datos desde el host de origen hasta el host de destino. Los protocolos IPv4 e IPv6 son protocolos de capa de Internet. Cada host tiene una dirección IP y un prefijo que se usan para determinar direcciones de red. Los enrutadores se usan para conectar redes.

Enlace

La capa de enlace, o acceso a medios, proporciona la conexión a medios físicos. Los tipos de redes más comunes son Ethernet (802.3) cableada y Wi-Fi (802.11) inalámbrica. Cada dispositivo físico tiene una dirección de Control de Acceso a los Medios (MAC), también conocida como dirección de hardware, para identificar el destino de paquetes en el segmento de red local.


# Descripción de nombres de interfaces de red
Cada puerto de red en un sistema tiene un nombre, que usted usa para configurarlo e identificarlo.

Versiones anteriores de Red Hat Enterprise Linux usaban nombres como eth0, eth1 y eth2 para cada interfaz de red. El nombre de la interfaz eth0 fue el primer puerto de red detectado por el sistema operativo; eth1 fue la segunda interfaz y así sucesivamente. Sin embargo, a medida que se agregaban y eliminaban dispositivos, el mecanismo que los detectaba y los nombraba podía cambiar el nombre que recibía cada interfaz. Además, el estándar PCIe no garantiza el orden en el que se detectan los dispositivos PCIe durante el inicio, lo que podría cambiar la denominación del dispositivo inesperadamente debido a las variaciones durante el inicio del dispositivo o del sistema.

En Red Hat Enterprise Linux 7 y versiones posteriores, el sistema de nombres predeterminado genera nombres que son uniformes en los reinicios. En lugar de basarse en el orden de detección, la asignación de nombres de la interfaz de red se basa en la información del firmware, la topología del bus PCI y el tipo de dispositivo de red. Sin nombres de dispositivos uniformes, el kernel de Linux asigna nombres a las interfaces de red usadas en versiones anteriores de Red Hat Enterprise Linux mediante la combinación de un prefijo fijo y un índice.

Los nombres de la interfaz de red comienzan con el tipo de interfaz:

Las interfaces de Ethernet comienzan con en.

Las interfaces WLAN comienzan con wl.

Las interfaces WWAN comienzan con ww.

El resto del nombre de la interfaz después del tipo se basa en la información del firmware del servidor o se determina por la ubicación del dispositivo en la topología PCI.

oN indica un dispositivo integrado con un índice N único del firmware del servidor. El nombre eno1 es el dispositivo Ethernet integrado 1.

sN indica un dispositivo en la ranura PCI hotplug N. Por ejemplo, ens3 es una tarjeta Ethernet en la ranura PCI hotplug 3.

pMsN indica un dispositivo PCI en el bus M en la ranura N. Una interfaz wlp4s0 es una tarjeta WLAN en el bus PCI 4 en la ranura 0. Si la tarjeta es un dispositivo multifunción (como una tarjeta Ethernet con varios puertos o un dispositivo con Ethernet más alguna otra función), puede ver fN al nombre del dispositivo. Una interfaz enp0s1f0 es la función 0 de la tarjeta Ethernet en el bus 0 en la ranura 1. También puede haber una segunda interfaz llamada enp0s1f1 que es la función 1 de ese mismo dispositivo.

La asignación de nombres persistente significa que cuando se establece el nombre para una interfaz de red en el sistema, el nombre de la interfaz no cambia, incluso si agrega o elimina hardware. Un comportamiento de asignación de nombres persistente es que un sistema con una sola interfaz generar un nombre de dispositivo usando un esquema de información de hardware y no se espera que use el esquema de asignación de nombres del kernel eth0.

# Redes IPv4
Aunque actualmente IPv4 sigue siendo el esquema de direccionamiento más común en las redes empresariales, IPv6 ha superado el uso de IPv4 en las redes móviles. Necesita un conocimiento básico de las redes IPv4 para gestionar las redes en sus servidores.


# Direcciones IPv4
Una dirección IPv4 es un número de 32 bits, expresado en decimales como cuatro octetos de 8 bits cuyo valor varía entre 0 y 255, separado por puntos. La dirección se divide en dos partes: el prefijo de red y el número de host. El prefijo de red identifica una subred física o virtual única. El número de host identifica un host específico en la subred. Todos los hosts en la misma subred tienen el mismo prefijo de red y pueden comunicarse entre sí directamente sin un enrutador. Una puerta de enlace de red conecta diferentes redes y un enrutador de red generalmente funciona como puerta de enlace para una subred.

Nota:
    Una subred es un segmento de una red más grande, y el uso del término depende del contexto. Una red IP se divide en varios segmentos de red más pequeños. Por lo general, el segmento se refiere a la capa de enlace física o virtual, mientras que la subred se refiere al direccionamiento lógico de la capa de red para el segmento correspondiente.

Además, dividir en subredes una dirección de red grande asignada la subdivide en varios segmentos de red más pequeños. En esta sección IPv4, se presentan las direcciones de red que se implementan como subredes individuales. La próxima sección de IPv6 incluye otro contexto, donde las redes grandes se dividen en subredes múltiples.

En la especificación IPv4 original, los prefijos de red permitidos eran uno de los tres tamaños fijos para paquetes de unidifusión que tienen un solo origen y destino. El prefijo de red puede ser de 8 bits (clase A), 16 bits (clase B) o 24 bits (clase C). Hoy en día, la cantidad de bits en el prefijo de red es variable, lo que significa que el prefijo puede ser cualquier número en el rango admitido y esta nueva especificación se denomina enrutamiento entre dominios sin clase (CIDR). Si bien las clases de dirección fija ya no están en uso, muchos profesionales de redes aún se refieren a redes con prefijos de red de 8, 16 o 24 bits que usan la designación original de clase A, B o C.

Una máscara de red (netmask) es una máscara binaria cuya longitud indica cuántos bits pertenecen al prefijo de red que identifica la subred. Debido a que una dirección IPv4 siempre tiene una longitud de 32 bits, una subred con una máscara de red más larga tiene menos bits disponibles para identificar hosts, lo que significa menos hosts posibles. Una subred con una máscara de red más corta tiene más bits disponibles para identificar hosts, lo que significa más hosts posibles y una subred más grande.

Las máscaras de red se expresan en una de dos formas, que se usan de forma rutinaria. La primera forma, conocida como notación CIDR, agrega una barra oblicua (/) y un número entero hasta 32 que indica la cantidad de bits en la máscara binaria. La segunda notación muestra el número de bits en la máscara binaria como cuatro octetos de 8 bits en formato decimal.


# Máscaras de red y subredes IPv4
La cantidad de direcciones de host disponibles en una subred depende del tamaño del prefijo de red. Por ejemplo, un prefijo de red de /24 deja 8 bits, o 255 direcciones de host posibles en la subred. Un prefijo de red de /16 deja 16 bits, o 65536 direcciones de host posibles en la subred.

La dirección de red para una subred es la dirección más baja posible en una subred, donde el número de host es todo ceros binarios.

La dirección de difusión para una subred es la dirección más alta posible en una subred, donde el número de host es todo binario, y es una dirección especial para transmitir paquetes a todos los hosts de la subred.

La dirección de la puerta de enlace para una subred puede ser cualquier número de host único en la subred, pero generalmente se establece en el primer número de host disponible, que es un número binario de todos los ceros, excepto un '1' en el último bit. Esta convención de numeración de puerta de enlace no es obligatoria y las subredes que no necesitan comunicación externa no establecen una puerta de enlace de red.

Las siguientes figuras ilustran cómo se usan una dirección IP y una máscara de red para calcular el prefijo de red y el número de host para una subred. Realice un cálculo AND binario en el que cada bit en la dirección IP y máscara de red sea binaria y se compare cada bit con su bit correspondiente en la dirección P y máscara de red hasta la longitud del prefijo. En un cálculo AND, ambos bits deben ser un '1' para que el resultado sea un '1', y todas las demás combinaciones dan como resultado '0'. Realice un cálculo OR binario en los bits restantes en el número de host, donde cualquiera de los bits puede ser un '1' para que el resultado sea un '1'. En un cálculo OR binario, solo dos bits '0' dan como resultado un '0'.


# Ejemplos de cálculos de red
En el siguiente ejemplo, identifique la máscara de red primero y luego realice los cálculos binarios. Una máscara de red de /24 significa que los 24 bits principales de la dirección definen la dirección de red (192.168.1.0). En este escenario, hay 8 bits, o 254 direcciones, disponibles para el direccionamiento de host.

Tabla 11.1. Dirección IPv4 de 192.168.1.107/24

Prefijo de red /	/24 o 255.255.255.0	/ 11111111.11111111.11111111.00000000
Dirección de host/	192.168.1.107/	11000000.10101000.00000001.01101011
Dirección de red/	192.168.1.0/	11000000.10101000.00000001.00000000
Rango de direcciones para hosts en subred/	192.168.1.1 - 192.168.1.254/	11000000.10101000.00000001.00000001 a 11000000.10101000.00000001.11111110
Dirección de difusión	192.168.1.255 /	11000000.10101000.00000001.11111111

En el siguiente ejemplo, una máscara de red /19 es un prefijo de red válido que usa solo un octeto parcial. Las máscaras de red de longitud variable permiten subredes con una cantidad diferente de hosts que las máscaras de red de octetos completos. Los 13 bits restantes, u 8190 direcciones, están disponibles para el direccionamiento de host.

Tabla 11.2. Dirección IPv4 de 172.16.181.23/19

Prefijo de red /	/19 o 255.255.224.0 /	11111111.11111111.11100000.00000000
Dirección de host/	172.16.181.23/	10101100.00010000.10110101.00010111
Dirección de red/	172.16.160.0/	10101100.00010000.10100000.00000000
Rango de direcciones para hosts en subred/	172.16.160.1 - 172.16.191.254/	10101100.00010000.10100000.00000001 a 10101100.00010000.10111111.11111110
Dirección de difusión/	172.16.191.255 /	10101100.00010000.10111111.11111111

En el siguiente ejemplo, /8 indica una red grande. Solo el primer octeto se usa para el prefijo de red (10.0.0.0). Los 24 bits restantes, o 16,777,214 direcciones, están disponibles para el direccionamiento de host. La dirección de difusión 10.255.255.255 es la última dirección de la red.

Tabla 11.3. Dirección IPv4 de 10.1.1.18/8

Prefijo de red /	/8 o 255.0.0.0 /	11111111.00000000.00000000.00000000
Dirección de host/	10.1.1.18 /	00001010.00000001.00000001.00010010
Dirección de red/	10.0.0.0 /	00001010.00000000.00000000.00000000
Rango de direcciones para hosts en subred/	10.0.0.1 - 10.255.255.254/	00001010.00000000.00000000.00000001 a 00001010.11111111.11111111.11111110
Dirección de difusión/	10.255.255.255/	00001010.11111111.11111111.11111111


# Rutas IPv4
Los paquetes de red se mueven de un host a otro en una subred y a través de enrutadores de una red a otra. Cada host tiene una tabla de enrutamiento, que determina qué interfaz de red es correcta para enviar paquetes a redes particulares. Una entrada de la tabla de enrutamiento enumera la red de destino, la interfaz de red que se debe usar y la dirección IP del enrutador que reenviará el paquete en su destino final. La entrada de la tabla de enrutamiento que coincide con el prefijo de red de la dirección de destino se usa para enrutar el paquete. Si varias entradas son válidas para la dirección de destino, se usa la entrada con el prefijo más largo.

Si la red de destino no coincide con una entrada más específica, el paquete se enruta con la entrada predeterminada 0.0.0.0/0. Esta ruta predeterminada apunta al enrutador de la puerta de enlace en una subred local a la que puede acceder el host.

Cuando un enrutador recibe paquetes que no están dirigidos a sí mismo, el enrutador reenvía el tráfico en función de su propia tabla de enrutamiento. El reenvío puede enviar el paquete directamente al host de destino si este enrutador está en la subred de destino, o reenviar nuevamente el paquete a la red de otro enrutador. El reenvío de paquetes en los enrutadores continúa hasta que el paquete alcanza la red y el host de destino solicitados.

Tabla 11.4. Ejemplo de tabla de enrutamiento para la máquina hostb

Destino /	Interfaz /	Enrutador (si es necesario)
192.168.5.0/24 /	enp0s1f0	 
192.168.6.0/24 /	enp0s2f0	 
172.17.0.0/16 /	enp0s1f0 /	192.168.5.1
0.0.0.0/0 (predeterminado) /	enp0s1f0 /	192.168.5.1

Considere el diagrama de red y la tabla de enrutamiento de red anteriores.

* El tráfico de red desde la máquina hostb a cualquier host en la red 192.168.6.0/24 se transmite directamente a través de la interfaz enp0s2f0.

* Este tráfico se debe a que la máquina hostb tiene una interfaz conectada a esa red y es la coincidencia más cercana a la entrada de la ruta.

* El tráfico de red desde la máquina hostb a un host con la dirección IP 172.17.50.120 usa la interfaz enp0s1f0 porque el tráfico coincide con la tercera entrada en la tabla de enrutamiento.

* La máquina hostb no tiene una interfaz conectada directamente a esta red, por lo que este tráfico se envía al enrutador del siguiente salto con la dirección 192.168.5.1, que es accesible a través de la interfaz enp0s1f0. A continuación, el tráfico se reenvía a su destino.

* Debido a que la máquina hostb no tiene una interfaz conectada directamente a la red 172.17.0.0/16, alguien con conocimiento de la topología de la red debe agregar esta entrada de ruta a la tabla de enrutamiento.

* El tráfico de red con un destino que no coincide con ninguna entrada en la tabla de enrutamiento se envía a la ruta predeterminada. La ruta predeterminada, designada por 0.0.0.0/0, se muestra en la cuarta entrada.

* Por ejemplo, todo el tráfico de la máquina hostb a Internet se reenvía al enrutador del siguiente salto con la dirección 192.168.5.1 que es accesible a través de la interfaz enp0s1f0. A continuación, el tráfico se reenvía a su destino.


Configuración de la ruta y la dirección IPv4
Un servidor puede establecer automáticamente su configuración de red IPv4 al comunicarse con un servidor DHCP. Un cliente DHCP local consulta la subred mediante un protocolo de capa de enlace para localizar un servidor DHCP o proxy, y negocia el uso de una dirección única y otras configuraciones para un período de concesión específico. El cliente debe solicitar periódicamente la renovación de la concesión (lease) para mantener el uso de la configuración de red asignada.

Como alternativa, puede configurar un servidor para usar una configuración estática de la red. La configuración de red estática se lee desde los archivos de configuración locales. La configuración que use debe ser adecuada para su subred. Coordine con su administrador de red para evitar conflictos con otros servidores en las mismas subredes.

Redes IPv6
IPv6 está diseñado para ampliar en gran medida el número total de direcciones de dispositivos disponibles. IPv6 se usa tanto en redes empresariales como para comunicaciones móviles. La mayoría, si no todos, los proveedores de servicios de Internet (ISP) usan ampliamente IPv6 para la asignación a equipos internos y para la asignación dinámica de dispositivos de clientes.

IPv6 también se puede usar en paralelo con IPv4 en un modelo de pila doble. Una sola interfaz de red puede tener ambas direcciones IPv4 o IPv6. De forma predeterminada, Red Hat Enterprise Linux opera en un modo de pila doble (dual-stack).

Direcciones IPv6
Una dirección IPv6 es un número de 128 bits que, en general, se expresa en ocho grupos separados por dos puntos de cuatro cuartetos (medio byte) hexadecimales. Cada cuarteto representa cuatro bits de la dirección IPv6, por lo que cada grupo representa 16 bits de la dirección IPv6.

2001:0db8:0000:0010:0000:0000:0000:0001
Para simplificar la escritura de direcciones IPv6, no son necesarios los ceros a la izquierda en un grupos separado por dos puntos. Sin embargo, se debe escribir al menos un dígito hexadecimal en cada grupo separado por dos puntos.

2001:db8:0:10:0:0:0:1
Dado que las direcciones con largas cadenas de ceros son habituales, uno o más grupos de ceros consecutivos pueden combinarse con exactamente un bloque de dos caracteres :: con dos puntos.

2001:db8:0:10::1
La dirección IPv6 2001:db8::0010:0:0:0:1, aunque es una representación válida, es una forma menos conveniente de escribir la dirección de ejemplo. Esta representación diferente puede confundir a los administradores que son nuevos en IPv6. En la siguiente lista, se muestran algunos consejos para escribir direcciones que se puedan leer de manera consistente:

Suprima los ceros a la izquierda en un grupo.

Use un bloque de dos puntos :: para acortar la dirección tanto como sea posible.

Si una dirección contiene dos grupos de ceros consecutivos, de igual longitud, acorte los grupos de ceros situados más a la izquierda a :: y los grupos más a la derecha a :0: para cada grupo.

Aunque está permitido, no use :: para acortar un grupo único de ceros. Use :0: en su lugar, y guarde :: para grupos de ceros consecutivos.

Use siempre letras minúsculas para los caracteres hexadecimales de la a a la f.

Importante
Al incluir un puerto de red TCP o UDP después de una dirección IPv6, encierre siempre la dirección IPv6 entre corchetes de manera que el puerto no parezca formar parte de la dirección.

[2001:db8:0:10::1]:80
Subredes IPv6
Una dirección de monodifusión IPv6 normal se divide en dos partes: el prefijo de red y la ID de la interfaz. El prefijo de red identifica la subred. Dos interfaces de red en la misma subred no pueden tener el mismo ID de la interfaz: el ID de la interfaz identifica una interfaz en particular en la subred.

A diferencia de IPv4, IPv6 tiene una máscara de subred estándar, /64, que se usa para casi todas las direcciones normales. En este caso, una mitad de la dirección de 128 bits es el prefijo de red y la otra mitad es el ID de la interfaz. Con 64 bits para direcciones de host, una sola subred podría contener, en teoría, 2^64 hosts.

En general, el proveedor de red asignará un prefijo más corto a una organización, como /48. Esto permite que el resto de la parte de red quede libre para asignar subredes (siempre de longitud`/64` como máximo) de ese prefijo asignado. Por ejemplo, cuando se asigna un prefijo de asignación /48, hay 16 bits disponibles para hasta 65536 subredes.


Tabla 11.5. Redes y direcciones IPv6 comunes

Dirección o red IPv6	Propósito	Descripción
::1/128	localhost	El equivalente de IPv6 a la dirección 127.0.0.1/8, establecido en la interfaz de bucle invertido.
::	La dirección no especificada	El equivalente de IPv6 a 0.0.0.0. Para un servicio de red, esto podría indicar que está escuchando todas las direcciones IP completamente configuradas.
::/0	La ruta predeterminada (la Internet IPv6)	El equivalente de IPv6 de la dirección 0.0.0.0/0. La ruta predeterminada en la tabla de enrutamiento coincide con esta red; el enrutador para esta red es a donde se envía todo el tráfico cuando no hay una mejor ruta.
2000::/3	Direcciones de monodifusión globales	La Autoridad de Números Asignados en Internet (IANA) asigna actualmente las direcciones IPv6 "normales" desde este espacio. Las direcciones incluyen todas las redes que van desde 2000::/16 hasta 3fff::/16.
fd00::/8	Direcciones locales únicas (RFC 4193)	IPv6 no tiene un equivalente directo del espacio de dirección privada RFC 1918, aunque este rango de red es cercano. Un sitio puede usar estas redes para asignar de manera automática un espacio de dirección IP enrutable privada dentro de la organización. Sin embargo, estas redes no se pueden usar en la Internet global. El sitio debe seleccionar de manera aleatoria un /48 de este espacio, pero en general puede generar subredes de la asignación en redes con /64.
fe80::/10	Direcciones de enlace-local	Todas las interfaces IPv6 configuran automáticamente una dirección monodifusión de enlace-local que solo funciona en el vínculo local de la red fe80::/64. Sin embargo, todo el rango fe80::/10 está reservado para ser usado en el futuro por el enlace local. Este tema se analiza en más detalle posteriormente.
ff00::/8	Multidifusión	El equivalente de IPv6 de la dirección 224.0.0.0/4. Multidifusión se usa para transmitir a varios hosts al mismo tiempo y es particularmente importante en IPv6 porque no tiene direcciones de difusión.

Importante
La tabla anterior enumera las asignaciones de direcciones de red que están reservadas para fines específicos. Estas asignaciones pueden consistir en muchas redes. Recuerde que las redes IPv6 asignadas desde los espacios de direcciones de monodifusión global y monodifusión de enlace-local tienen una máscara de red estándar /64.

Una dirección de enlace-local en IPv6 es una dirección no enrutable que el sistema usa solo para comunicarse con sistemas en el mismo enlace de red. Para garantizar que la dirección IP sea única, el sistema usa un método específico para computar el ID de interfaz de la dirección de enlace-local.

Nota
En un principio, el ID de la interfaz para la dirección de enlace-local IPv6 se creó a partir de la dirección MAC del dispositivo de red. La exposición de la dirección MAC como parte de la dirección IPv6 puede causar algunos problemas de seguridad y privacidad, ya que es posible identificar y seguir una computadora en la red.

De forma predeterminada, en Red Hat Enterprise Linux 9, NetworkManager genera un ID de interfaz aleatorio, pero estable, para la interfaz, de acuerdo con el algoritmo en RFC 7217. Este algoritmo se controla mediante la configuración de la conexión ipv6.addr-gen-mode que se establece de forma predeterminada en stable-privacy.

Las extensiones de privacidad de IPv6 (RFC 4941) son una solución diferente a la misma preocupación y están controladas por diferentes configuraciones, que están deshabilitadas de manera predeterminada.

Puede usar el comando ip addr show para recuperar la dirección de enlace-local IPv6, como en el siguiente ejemplo. Agregue la opción -br para obtener una breve lista de direcciones solamente.

[user@host ~]$ ip addr show dev eth0
3: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 52:54:00:01:fa:0a brd ff:ff:ff:ff:ff:ff
    inet 10.42.0.1/16 brd 10.42.255.255 scope global noprefixroute eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::7418:cf98:c742:3681/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
Agregue la opción -br para obtener una breve lista de direcciones IPv4 e IPv6, solamente.

[user@host ~]$ ip -br addr show dev eth0
eth0          UP          10.42.0.1/16 fe80::7418:cf98:c742:3681/64
Para que funcione correctamente, IPv6 se basa en la dirección de enlace-local. La interfaz mantiene siempre esa dirección incluso cuando asigna una dirección IPv6 enrutable de forma manual o con un método automatizado.

La multidifusión permite que un sistema envíe tráfico a una dirección IP especial que es recibida por múltiples sistemas. La multidifusión difiere de la difusión porque los paquetes de difusión no son enrutables y solo llegan a los hosts de la subred local. Por el contrario, los paquetes de multidifusión se enrutan a hosts específicos que anunciaron una solicitud para los paquetes de multidifusión direccionados de forma única. Los paquetes de multidifusión pueden enrutarse a otras subredes, si todos los enrutadores intermediarios admiten el reenvío de solicitudes de multidifusión y enrutamiento.

La multidifusión desempeña un rol más importante en IPv6 que en IPv4 ya que no hay una dirección de difusión en IPv6. La dirección IPv6 ff02::1 es una dirección de multidifusión clave que se usa como dirección de enlace-local all-nodes y se comporta como una dirección de difusión. Puede hacer ping a esta dirección para enviar el tráfico a todos los nodos del enlace. Las direcciones de multidifusión de ámbito de vínculo (que empiezan con ff02::/8) deben especificarse con un identificador de ámbito, al igual que una dirección de enlace-local.

[user@host ~]$ ping6 ff02::1%ens3
PING ff02::1%ens3(ff02::1) 56 data bytes
64 bytes from fe80::211:22ff:feaa:bbcc: icmp_seq=1 ttl=64 time=0.072 ms
64 bytes from fe80::200:aaff:fe33:2211: icmp_seq=1 ttl=64 time=102 ms (DUP!)
64 bytes from fe80::bcd:efff:fea1:b2c3: icmp_seq=1 ttl=64 time=103 ms (DUP!)
64 bytes from fe80::211:22ff:feaa:bbcc: icmp_seq=2 ttl=64 time=0.079 ms
...output omitted...
Configuración de dirección IPv6
IPv4 cuenta con dos maneras para configurar las direcciones en las interfaces de red. El administrador puede configurar las direcciones de red en forma manual en las interfaces o de manera dinámica con DHCP. IPv6 admite la configuración manual y dos métodos de configuración dinámica, uno de los cuales es DHCPv6.

Puede seleccionar ID de interfaz para direcciones IPv6 estáticas, similar a IPv4. En IPv4, no se pueden usar dos direcciones en una red: la dirección más baja, que es la dirección de red y la dirección más alta, que es la dirección de difusión. En IPv6, se reservan dos ID de interfaz y no se pueden usar como direcciones de interfaz de host normales:

El identificador de todos ceros 0000:0000:0000:0000 ("difusión por proximidad de enrutador de subred") usado por todos los enrutadores del vínculo. Por ejemplo, en la red 2001:db8::/64, la dirección anycast es 2001:db8::.

Identificadores desde fdff:ffff:ffff:ff80 hasta fdff:ffff:ffff:ffff.

Las negociaciones de concesión (lease) de DHCPv6 funcionan de manera diferente a IPv4 DHCP, ya que DHCPv6 no tiene una dirección de difusión. Un host envía una solicitud de DHCPv6 desde una dirección de enlace local hasta el puerto 547/UDP en el grupo de multidifusión de enlace local ff02::1:2 all-dhcp-servers específico. A continuación, el servidor DHCPv6 puede optar por enviar una respuesta con la información apropiada al puerto 546/UDP en la dirección de enlace-local del cliente.

El paquete dhcp en Red Hat Enterprise Linux 9 proporciona soporte para un servidor DHCPv6.

Además de DHCPv6, IPv6 también admite otro método de configuración dinámica, llamado Autoconfiguración de direcciones sin estado (SLAAC). Para usar SLAAC, un host configura su interfaz con una dirección de enlace local fe80::/64 y envía una solicitud de enrutador al grupo de multidifusión de enlace-local ff02::2 all-routers. Un enrutador IPv6 en el vínculo local responde a la dirección de enlace-local del host con el prefijo de subred previamente configurado y, posiblemente, con otra información relevante. El host usa el prefijo de red provisto con un ID de interfaz construido de la misma manera que para las direcciones de enlace-local. El enrutador envía, de manera periódica, actualizaciones multidifusión (anuncios de enrutador) para confirmar o actualizar la información de red proporcionada.

Con el paquete radvd en Red Hat Enterprise Linux 9, un enrutador IPv6 basado en Red Hat Enterprise Linux puede generar SLAAC a través de anuncios de enrutador.

Importante
Un sistema Red Hat Enterprise Linux 9 típico que está configurado para direcciones IPv4 dinámicas mediante DHCP se configura normalmente para IPv6 dinámico mediante SLAAC. Los hosts con una configuración de IPv6 dinámica pueden obtener inesperadamente direcciones IPv6 adicionales cuando se agrega un nuevo enrutador IPv6 a la red.

Algunas implementaciones IPv6 combinan SLAAC y DHCPv6, usan SLAAC para ofrecer información de la dirección de red, donde DHCPv6 proporciona más opciones de red, como servidores DNS y dominios de búsqueda.

Nombres de host y direcciones IP
Las direcciones IP no son fáciles de usar en el día a día. Los usuarios generalmente prefieren trabajar con nombres de host en lugar de cadenas de números. Linux tiene mecanismos de resolución de nombres para asignar un nombre de host a una dirección IP.

Un método es crear entradas estáticas para cada nombre de host en el archivo /etc/hosts de cada sistema. Con este método, debe actualizar manualmente cada copia del archivo hosts del servidor.

Cuando está configurado, puede buscar la dirección para un nombre de host (o un nombre de host de una dirección) con el servicio de red Sistema de Nombres de Dominio (DNS). DNS es una red distribuida de servidores que proporciona asignaciones de resolución de nombres. Para que la resolución de nombres funcione, se debe configurar un host para saber dónde contactar un servidor de nombres. El servidor de nombres no debe estar en la misma subred, pero el host debe tener acceso a ella. Una configuración de servidor de nombres generalmente se obtiene a través de DHCP o mediante la creación de una configuración de dirección estática en el archivo /etc/resolv.conf. Las siguientes secciones de este capítulo explican cómo configurar la resolución de nombres.