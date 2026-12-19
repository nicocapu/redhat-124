la jerarquia del sistema de archivos:
Los archivos de un sistema linux se guardan en sistemas de archivos que estan organizados en un arbol de directorios invertido conocido como jerarquia de sistema de archivos

arbol invertido:
/
├── bin -> usr/bin
├── boot
├── dev
├── etc
├── home
│   ├── alice
│   ├── bob
│   └── eve
├── root
├── run
├── sbin -> usr/sbin
├── tmp
├── usr
│   ├── bin
│   ├── local
│   ├── sbin
│   └── tmp -> ../var/tmp
└── var
    └── tmp

el directorio / es el directorio root que esta en la parte superior de la jerarquia este caracter tambien se usa como separador de nombres en los directorios de archivo
ejemplo:
/etc/issue

directorios importantes de red hat enterprise linux:
/boot: archivos para iniciar el proceso de arranque

/dev: archivos de dispositivos especiales que se usan para acceder al hardware

/etc: archivos de configuracion especificos del sistema

/home: directorio de inicio, donde los usuarios habituales guardan sus datos y los archivos de configuracion

/root: directorio de inicio para superusuario administrativo

/run: datos de tiempo de ejecucion para procesos que se iniciaron desde el ultimo arranque esto incluye archivos de id de procesos y archivo de bloqueo, el contenido de este directorio se vuelve a crear en el arranque nuevo

/tmp: un espacio con capacidad de escritura por parte de cualquier usuario del sistema donde se guardan los archivos temporales. los archivos a los que no se ha accedido o modificado en un tiempo de 10 dias son eliminados automaticamente del directorio. el directorio /var/tmp es lo mismo pero con la diferencia que el tiempo limite para el eliminado automatico es de 30 dias

/usr: software instalado, librerias compartidas, archivos y datos de solo lectura
    /usr/bin: comandos del usuraio
    /usr/sbin: comandos de administracion del sistema
    /usr/local: sofware personalizado a nivel local

/var: aqui se encuentran los archivos que cambian en forma dinamica como bases de datos, directorios de cache, archivos de registros, documentos en cola de impresion y contenido de sitio web
