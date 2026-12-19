man: comando utilizado para acceder al manual del sistema

las paginas del manual se almacenan en subdirectorios del directorio /usr/share/man

secciones comunes del manual de linux:
* comandos del usuario: ejecutables y programas de la shell
* llamadas al sistema: rutinas de kernel invocadas desde el espacio del usuario
* funciones de la libreria: proporcionadas por librerias de programas
* archivos especiales: como archivos de dispositivos
* formatos de archivo: para muchos archivos y estructuras de configuracion
* juegos y protectores de pantalla: seccion historica destinada a programas de entretenimiento
* convenciones, estandares y paginas varias: Protocolos y sistemas de archivos
* comandos de administracion del sistema y con privilegios: tareas de mantenimiento
* API del kernel de linux: llamadas internas del kernel

para diferenciar nombres de temas identicos las secciones del manual incluyen un numero entre parentesis despues del tema

ejemplo:  passwd(1) y  passwd(5)

los temas conocicos de la administracion se tratan en las secciones 1,5 y 8 (basandonos en la lista antes escrita)

man topic: se usa cuando quieres leer paginas especificas del manual

las paginas del manual muestran el contenido de una en una en orden alfanumerico.

man section topic: se utiliza para mostrar el tema de una pagina del manual para una seccion especifica

navegue y busque paginas del manual:

* spacebar: avanzar(abajo) una pantalla
* pagedown: avanzar una pantalla
* pageup: retroceder(arriba) una pantalla
* downarrow: avanza una linea
* uparrow: retrocede una linea
* D: avanza media pantalla
* U: retrocede media pantalla
* /string: buscar hacia adelante una cadena en la pagina del manual
* N: repetir la busqueda anterior hacia delante en la pagina del manual
* shift + N: repetir la busqueda anterior mas atras en la pagina del manual
* G: ir al inicio de la pagina del manual
* shift + G: ir al final de la pagina del manual
* Q: salir del manual y regresar al prompt de shel de comandos

Leer las paginas del manual:

* NAME: nombre del sujeto, generalmente un comando o nombre de un archivo, una descripcion breve
* SYNOPSIS: resumen de la sintaxis del comando
* DESCRIPTION: descripcion que proporciona una descripcion basica del tema
* OPTIONS: explicacion de las opciones de ejecucion del comando
* EXAMPLES: Ejemplos de como usar el comando
* FILES: una lista de archivos y directorios relacionados con la pagina del manual
* SEE ALSO: informacion relacionada, normalmente otros temas de la pagina del manual
* BUGS: errores conocidos en el software
* AUTHOR: informacion de las personas que han contribuido al desarrollo del tema


man -f = whatis : comando que muestra un resumen de una linea, para cada pagina que coincide

ejemplo:

[user@host ~]$ man -f passwd
passwd (1)           - update user's authentication tokens
passwd (1ossl)       - OpenSSL application commands
passwd (5)           - password file

man -k : este comando es una alternativa mas potente ya que no busca la palabra clave solo en los titulos, tambien lo hace en las descripciones de todas las paginas del manual

ejemplo:

[user@host ~]$ man -k passwd
chgpasswd (8)        - update group passwords in batch mode
chpasswd (8)         - update passwords in batch mode
fgetpwent_r (3)      - get passwd file entry reentrantly
getpwent_r (3)       - get passwd file entry reentrantly
gpasswd (1)          - administer /etc/group and /etc/gshadow



man -K(mayuscula): busca la palabra clave en la pagina de texto completo

ejemplo: [user@host ~]# man -K passwd
--Man-- next: cut(1p) [ view (return) | skip (Ctrl-D) | quit (Ctrl-C) ]
Ctrl-D
--Man-- next: logname(1p) [ view (return) | skip (Ctrl-D) | quit (Ctrl-C) ]
Ctrl-D
--Man-- next: sort(1p) [ view (return) | skip (Ctrl-D) | quit (Ctrl-C) ]
Ctrl-D
--Man-- next: xargs(1) [ view (return) | skip (Ctrl-D) | quit (Ctrl-C) ]
Ctrl-D
--Man-- next: chage(1) [ view (return) | skip (Ctrl-D) | quit (Ctrl-C) ]
Ctrl-C