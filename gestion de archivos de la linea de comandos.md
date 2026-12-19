crear, copiar, mover y eliminar archivos son operaciones basicas para un administrador de sistemas.
sin opciones algunos comandos se usan para interactuar con archivos o pueden manipular directorios con el conjunto de opciones adecuado

crear directorios:
    mkdir: este comando se usa para crear uno o mas directorios(o subdirectorios) tomando como argumento una lista de rutas a los directorios que se desea crear
ejemplo: 

[user@host ~]$ cd Documents
[user@host Documents]$ mkdir ProjectX ProjectY ProjectZ
[user@host Documents]$ ls
ProjectX  ProjectY ProjectZ

si el directorio existe o un directorio principal del directorio que esta intentando crear no existe el comando mkdir falla y muestra un error

la opcion de comando mkdir -p(parent) crea directorios principales faltantes para el destino solicitado

ejemplo:

[user@host Documents]$ mkdir -p Thesis/Chapter1 Thesis/Chapter2 Thesis/Chapter3
[user@host Documents]$ ls -R Thesis/
Thesis/:
Chapter1  Chapter2  Chapter3

Thesis/Chapter1:

Thesis/Chapter2:

Thesis/Chapter3:

OJO: tener cuidado con el tipeado cuando se usa mkdir -p ya que con un solo error de una letra o una mayuscula que no deberia tener crearia un nuevo directorio y el subdirectorio se guardaria en el directorio incorrecto

Copiar archivos y directorios:

cp: copia un archivo y lo crea en el directorio actual o en el especificado

ejemplo:

[user@host ~]$ cd Videos
[user@host Videos]$ cp blockbuster1.ogg blockbuster3.ogg
[user@host Videos]$ ls -l
total 0
-rw-rw-r--. 1 user user    0 Feb  8 16:23 blockbuster1.ogg
-rw-rw-r--. 1 user user    0 Feb  8 16:24 blockbuster2.ogg
-rw-rw-r--. 1 user user    0 Feb  8 16:34 blockbuster3.ogg

tambien se usa el comando cp para copiar varios archivos en un directorio. en este caso el utimo argumanto debe ser un directorio, los archivos copiados conservan su nombre original en el directorio nuevo y si ya existe uno con el mismo nombre se sobreescribe por el archivo nuevo

ejemplo: 

[user@host Documents]$ cp thesis_chapter1.txt thesis_chapter2.txt Thesis ProjectX
cp: -r not specified; omitting directory 'Thesis'
[user@host Documents]$ ls Thesis ProjectX
ProjectX:
thesis_chapter1.txt  thesis_chapter2.txt

Thesis:
Chapter1  Chapter2  Chapter3

En el ejemplo no se pudo copiar el directorio thesis, pero si se copiaron los archivos .txt

cp -r: usar el comando cp con la opcion -r permite copiar directorios, tener en cuenta que se pueden usar los directorios especiales "." y ".."

ejemplo: [user@host Documents]$ cd ProjectY
[user@host ProjectY]$ cp -r ../Thesis/ .
[user@host ProjectY]$ ls -lR
.:
total 0
drwxr-xr-x. 5 user user 54 Mar  7 15:08 Thesis

./Thesis:
total 0
drwxr-xr-x. 2 user user 6 Mar  7 15:08 Chapter1
drwxr-xr-x. 2 user user 6 Mar  7 15:08 Chapter2
drwxr-xr-x. 2 user user 6 Mar  7 15:08 Chapter3

./Thesis/Chapter1:
total 0

./Thesis/Chapter2:
total 0

./Thesis/Chapter3:
total 0

mover archivos y directorios: 

mv: mueve los archivos de una ubicacion a otra, si piensa que la ruta absoluta es el nombre completo de un archivo tener en cuenta que moverlo significa cambiar el nombre del archivo, el contenido de los archivos que mueve permanece sin cambios

en el siguiente ejemplo se ve como se usa mv para cambiar el nombre de los archivos
ejemplo:

[user@host Documents]$ ls -l
-rw-r--r--. 1 user user  7100 Mar  7 14:37 thesis_chapter1.txt
-rw-r--r--. 1 user user 11431 Mar  7 14:39 thesis_chapter2.txt
...output omitted...
[user@host Documents]$ mv thesis_chapter2.txt thesis_chapter2_reviewed.txt
[user@host Documents]$ ls -l
-rw-r--r--. 1 user user  7100 Mar  7 14:37 thesis_chapter1.txt
-rw-r--r--. 1 user user 11431 Mar  7 14:39 thesis_chapter2_reviewed.txt
...output omitted...

mv -v: se utiliza para mover archivos de un directorio a otro

ejemplo: 

[user@host Documents]$ ls Thesis/Chapter1
[user@host Documents]$
[user@host Documents]$ mv -v thesis_chapter1.txt Thesis/Chapter1
renamed 'thesis_chapter1.txt' -> 'Thesis/Chapter1/thesis_chapter1.txt'
[user@host Documents]$ ls Thesis/Chapter1
thesis_chapter1.txt
[user@host Documents]$ ls -l
-rw-r--r--. 1 user user 11431 Mar  7 14:39 thesis_chapter2_reviewed.txt
...output omitted...

eliminar archivos y directorios:

rm: elimina archivos de manera predeterminada, originalmente rm no elimina directorios.

rm -r: para eliminar directorios se utiliza la opcion -r en el comando rm

ejemplo:  

[user@host Documents]$ ls -l Thesis/Chapter1
-rw-r--r--. 1 user user 7100 Mar  7 14:37 thesis_chapter1.txt
[user@host Documents]$ rm Thesis/Chapter1/thesis_chapter1.txt
[user@host Documents]$ rm Thesis/Chapter1
rm: cannot remove 'Thesis/Chapter1': Is a directory
[user@host Documents]$ rm -r Thesis/Chapter1
[user@host Documents]$ ls -l Thesis
drwxr-xr-x. 2 user user 6 Mar  7 12:37 Chapter2
drwxr-xr-x. 2 user user 6 Mar  7 12:37 Chapter3

OJO: una vez eliminados los archivos no hay una forma de recuperarlos como la papelera de reciclaje de windows, se recomienda revisar bien su directorio actual y la ruta relativa en la que esta

rm -i: este comando se utiliza para pedir confirmacion de forma interactiva antes de la eliminacion
