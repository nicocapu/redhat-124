# USO DE VARIABLES SHELL

se usan para facilitar la ejecucion de comandos. se pueden usar la variable para facilitar la ejecucion de un comando con un argumento largo, cada shell tiene su propio conjunto de variable en cada shell no se transfieren de una shell a otra

ejemplo:

[user@host ~]$ VARIABLENAME=value
[user@host ~]$ COUNT=40
[user@host ~]$ first_name=John
[user@host ~]$ file1=/tmp/abc
[user@host ~]$ _ID=RH123

para acceder al valor de una variable se utiliza el signo de dolar($)

ejemplo:

[user@host ~]$ COUNT=40
[user@host ~]$ echo COUNT
COUNT
[user@host ~]$ echo $COUNT
40

tambien se usan para guardar nombres de archivos muy largos

ejemplo: 

[user@host ~]$ file1=/tmp/tmp.z9pXW0HqcC
[user@host ~]$ ls -l $file1
-rw-------. 1 student student 1452 Jan 22 14:39 /tmp/tmp.z9pXW0HqcC
[user@host ~]$ rm $file1
[user@host ~]$ ls -l $file1
total 0

IMPORTANTE:
se pueden utilizar las llaves de expansion pero a menudo son innecesarias

ejemplos:

[user@host ~]$ echo Repeat $COUNTx
Repeat

[user@host ~]$ echo Repeat ${COUNT}x
Repeat 40x
comandos:

set: se utiliza para enumerar todas la variables shell que se encuentran actualmente en tu shell.
less: se utiliza en conjunto para poder verla una pagina por vez

ejemplo: 
[user@host ~]$ set | less
BASH=/bin/bash
BASHOPTS=checkwinsize:cmdhist:complete_fullquote:expand_aliases:extglob:extquote\
:force_fignore:globasciiranges:histappend:interactive_comments:login_shell:progc\
omp:promptvars:sourcepath
BASHRCSOURCED=Y
...output omitted...

# configuracion de bash con variables de shell

las variables HISTFILE(especifica en que archivo se guardara el historial shell y de manera predeterminada lo guarda en ~/.bash_history.), HISTFILESIZE(especifica cuantos comandos deben guardarse en ese archivo del historial) y HISTTIMEFORMAT(define el formato para el sello de tiempo en cada comando del historial), afectan el historial de comando de la shell

ejemplo:

[user@host ~]$ history
...output omitted...
    6  ls /etc
    7  uptime
    8  ls -l
    9  date
   10  history
[user@host ~]$ HISTTIMEFORMAT="%F %T "
[user@host ~]$ history
...output omitted...
    6  2022-05-03 04:58:11 ls /etc
    7  2022-05-03 04:58:13 uptime
    8  2022-05-03 04:58:15 ls -l
    9  2022-05-03 04:58:16 date
   10  2022-05-03 04:58:18 history
   11  2022-05-03 04:59:10 HISTTIMEFORMAT="%F %T "
   12  2022-05-03 04:59:12 history

tambien esta la variable PS1 que controla el aspecto del prompt de shell

ejemplo:
[user@host ~]$ PS1="bash\$ "
bash$ PS1="[\u@\h \W]\$ "
[user@host ~]$

redhat recomienda finalizar el prompt ps1 con un espacio final de igual manera si un valor contiene un espacio dicho valor debe estar entre comillas de lo contrario se producen resultados inesperados
# Configuracion de programas con variables de entorno

si una variable shell no es una variable de entorno solo shell puede usarla si es una variable de entorno entonces la shell y los programas que se ejecuten desde esta pueden usar esa variable de entorno

export: se puede asignar cualquier variable definida en la shell como una variable de entorno usando el comando

ejemplo:

[user@host ~]$ EDITOR=vim
[user@host ~]$ export EDITOR

estas variables son utilizadas por las aplicaciones y sesiones para determinar su comportamiento

ejemplo

HOME + Nombre del archivo: se usa para indicar a los programas donde guardar los archivos

LANG: establece la configuracion regional

ejemplo:

[user@host ~]$ date
Tue Jan 22 16:37:45 CST 2019
[user@host ~]$ export LANG=fr_FR.UTF-8
[user@host ~]$ date
mar. janv. 22 16:38:14 CST 2019

PATH: contiene una lista de directorios separados por 2 puntos que contienen programas

ejemplo:

[user@host ~]$ echo $PATH
/home/user/.local/bin:/home/user/bin:/usr/share/Modules/bin:/usr/local/bin:/usr/bin:/usr/local/sbin:/usr/sbin

se pueden agregar directorios a la variable PATH, por ejemplo si tienes scrpts o programas ejecutables en /home/user/sbin puede anexar este directorio a su PATH

EJEMPLO:

[user@host ~]$ export PATH=${PATH}:/home/user/sbin

env: se usa para enumerar todas las variables de entorno

ejemplo:
[user@host ~]$ env
...output omitted...
LANG=en_US.UTF-8
HISTCONTROL=ignoredups
HOSTNAME=host.example.com
XDG_SESSION_ID=4
...output omitted...

# configuracion del editor de texto predeterminado

la variable editor especifica el editor de texto
ejemplo:
[user@host ~]$ export EDITOR=nano

# configuracion automatica de variables

para configurar automaticamente las variables de shell puede editar los script de arranque de bash

los scripts exactos dependen de 4 factores

* shell interactiva
    * el usuario ingresa comandos directamente
* shell no interactiva
    * se ejecuta en segundo plano sin la intervension del usuario
    * Las shells no interactivas invocan cualquier archivo que defina la variable BASH_ENV. Esta variable no se define de forma predeterminada.
* shell con inicio de sesion
    * Se invoca una shell de inicio de sesion cuando un usuario inicia sesion localmente a traves del terminal o de forma remota a traves del protocolo SSH
    * Para shells de inicio de sesion interactivas, los archivos /etc/profile y ~/.bash_profile configuran el entorno Bash. Los archivos /etc/profile y ~/.bash_profile tambien obtienen los archivos /etc/bashrc y ~/.bashrc, respectivamente
    * Para crear una variable que este disponible para todas sus shells interactivas, edite el archivo ~/.bashrc. Para aplicar una variable solo una vez despues de que el usuario inicie sesion, definala en el archivo ~/.bash_profile.

    ejemplo: 
            # .bash_profile

        # Get the aliases and functions
        if [ -f ~/.bashrc ]; then
                . ~/.bashrc
        fi

        # User specific environment and startup programs
        export EDITOR=nano
* shell sin inicio de sesion 
    * Una shell sin inicio de sesion se invoca desde una sesion existente, como abrir un terminal desde la GUI de GNOME
    *  los archivos /etc/bashrc y ~/.bashrc configuran el entorno Bash. Mientras que los archivos /etc/profile y /etc/bashrc se aplican a todo el sistema, los archivos ~/.bash_profile y ~/.bashrc son especificos del usuario.

# alias de bash

son atajos a otros comandos de bash
ejemplo:
[user@host ~]$ alias hello='echo "Hello, this is a long string."'

[user@host ~]$ hello
Hello, this is a long string.

Agregar alias al archivo ~/.bashrc de un usuario para que esten disponibles en cualquier shell interactiva.

# deshacer y exportar variables y alias

unset: se usa para deshacer la configuracion y la exportacion de una variable

ejemplo: 
[user@host ~]$ echo $file1
/tmp/tmp.z9pXW0HqcC
[user@host ~]$ unset file1
[user@host ~]$ echo $file1

[user@host ~]$

export -n: se usa cuando quieres deshacer la exportacion de una variable pero no su configuracion

ejemplo:

[user@host ~]$ export -n PS1

unalias: para anular la configuracion de un alias
ejemplo: 
[user@host ~]$ unalias hello


