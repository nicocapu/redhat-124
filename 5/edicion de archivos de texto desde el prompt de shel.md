editar archivos con Vim:
Vim es una version mejorada del editor vi de linux

ventajas del editor de vim: 
* se utiliza para editar archivos de configuracion basdos en texto
* puede editar archivos de texto desde una terminal o desde inicios de sesion remotos
* no se necesita acceso para acceder a un escritorio grafico para editar archivos en un servidor
* se instala de manera predeterminada en un servidor
* vim a menudo se usa como la implementacion de vi en otros sistemas operativos

INTRODUCCION A VIM:

puede instalar el editor vim en redhat con cualquiera de estos 2 paquetes
* vim-minimal: puede instalar el editor vi con funciones centrales

ejemplo:
[user@host ~]$ vi filename

* vim-enhanced: para instalar el editor de vim, es mucho mas completo que vim-minimal

si vim enhaced esta instalado se configura un alias de shell para que si los usuarios normales ejecutan el comando vi obtienen automaticamente el comando vim en su lugar, si se quiere usar el comando vi se debe escribir \vi para anular el alias temporalmente

MODOS DE OPERACION DE VIM: 

el editor de vim contine distintos modos de operacion:
* modo de comando: se usa para navegar cortar , pegar y otros tipos de modificaciones de texto, dentro del modo comando se puede acceder a funciones especificas
    * pulsacion de tecla i: ingresa al modo insercion donde cada texto ingresado se convierte en parte del archivo
    * pulsacion de tecla v: ingresa al modo visual en el cual se pueden seleccionar varios caracteres para la manipulacion de texto Use Shift+V para lineas multiples y Ctrl+V para seleccionar en bloque. Para salir del modo visual, use las teclas v, Shift+V o Ctrl+V.
    * pulsacion de tecla : : se inicia el modo de comandos ampliado paa tareas como la escritura del archivo y la salida del editor vim
* modo de comando extendido
* modo de edicion
* modo visual


siempre hay que verificar en que modo se encuentra uno ya que las pulsaciones de las teclas varia en cada modo

Nota:
Si no esta seguro del modo que Vim esta usando, presione Esc un par de veces para volver al modo de comandos. Es seguro presionar la tecla Esc en modo comando repetidamente.

flujo de trabajo minimo y asico de vim: 

    teclas y comandos de vim:
    * u: deshace la edicion mas reciente
    * x: borra un solo caracter
    * h: mueve el cursor hacia la izquierda
    * j: mueve el cursor hacia abajo
    * k: mueve el cursor hacia arriba
    * i: mueve el cursor hacia la derecha
    * a: agrega texto al final de la linea actual
    * :w : escribe(guarda) el archivo y permanece en modo comandos para seguir editando
    * :wq : escribe(guarda)el archivo y sale de vim
    * :q! : sale de vim descartando los cambios realizados en la ultima escritura

reorganizacion de texto existente:

en Vim se puede copiar y pegar usando los caracteres "Y" y "P". colocando el cursor en el primer caracter que se seleccionara; luego ingrese al modo visual, use las teclas de flechas para seleccionar el texto que se sesea copiar y presione Y; luego coloque el cursor en la nueva posicion y presione P

Modo visual en Vim:

este modo se utiliza para resaltar y manipular el texto en diferentes lineas y columnas, se ingresa utilizando las siguientes combinaciones

* modo caracteres: v
* modo de linea: shift + v
* modo de bloques: crtl + v

archivos de configuracion: 

/etc/vimrc y  ~/.vimrc alteran el comportamiento del editor vim ya sea para un usuario especifico o para todo el sistema. Dentro de estos archivos de configuracion, puede especificar el comportamiento, como el espaciado de tabulacion predeterminado, el resaltado de sintaxis, los esquemas de color y mas.

La modificacion del comportamiento del editor vim es particularmente util cuando se trabaja con lenguajes como YAML, que tienen requisitos de sintaxis estrictos. Considere el siguiente archivo ~/.vimrc, que establece la tabulacion predeterminada (indicada por los caracteres ts) en dos espacios al editar archivos YAML. El archivo tambien incluye el parametro set number para mostrar los numeros de linea mientras se editan todos los archivos.

ejemplo:

[user@host ~]$ cat ~/.vimrc
autocmd FileType yaml setlocal ts=2
set number