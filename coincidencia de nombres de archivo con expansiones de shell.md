principales expansiones que realiza shell de bash:

1. expansion de llaves puede generar multiples cadenas de caracteres
2. expansion de tilde que se expande a una ruta o a un directorio de inicio  de usuario
3. expansion de variables que reemplaza el texto con el valor almacenado en una variable de shell
4. sustitucion de comandos que reemplaza el texto con la salida de un comando
5. expansion de nombre de ruta que ayuda a seleccionar uno o mas archivos por coincidencia de patrones

expansion del nombre de ruta y coincidencia de patrones:
esta expande un patron de carateres especiales que representan comodines o clases de caracteres en una lista de nombres de archivo que coinciden con el patron

* : cualquier cadena de 0 o mas caracteres
? : cualquier caracter individual
[a b c ....]: cualquier caracter con la clase incluida entre corchetes
[!a b c ....]: cualquier caracter que noeste la clase incluida entre corchetes
[^abc...]: cualquier caracter que no este en la lista incluida
[[:alpha:]] : cualquier caracter alfabetico
[[:lower:]] : cualquier caracter en minusculas
[[:upper:]] : cualquier caracter en mayusculas
[[:alnum:]] : cualquier digito o caracter alfabetico
[[:punct:]] : cualquier caracter imprimible que no sea un espacio o alfanumerico
[[:digit:]] : cualquier digito de 0 a 9
[[:space:]] : cualquier caracter de espacio en blanco, que pueda incluir tabulaciones, nuevas lineas, retornos de carro, fuentes de formulario o espacios

ejemplo(se crean archivos nuevos):
[user@host ~]$ mkdir glob; cd glob
[user@host glob]$ touch alfa bravo charlie delta echo able baker cast dog easy
[user@host glob]$ ls
able  alfa  baker  bravo  cast  charlie  delta  dog  easy  echo
[user@host glob]$

ejemplo:
[user@host glob]$ ls a*
able  alfa
[user@host glob]$ ls *a*
able  alfa  baker  bravo  cast  charlie  delta  easy
[user@host glob]$ ls [ac]*
able  alfa  cast  charlie

usando llenando el largo del documento con signos de interrogacion se encuentran los documentos cuyo nmbre tenga ese largo

ejemplo:
[user@host glob]$ ls ????
able  cast  easy  echo
[user@host glob]$ ls ?????
baker  bravo  delta

expansion de llaves: esta se utiliza para generar cadenas discrecionales de caracteres basicamente para cuando se quiere buscar por varios nombres  de archivos que son del mismo tipo se utilizan llaves({}) y comas(,) para agilizar la escritura del comando evitando escribir una y otra vez el tipo del archivo

ejemplo:
[user@host glob]$ echo {Sunday,Monday,Tuesday,Wednesday}.log
Sunday.log Monday.log Tuesday.log Wednesday.log
[user@host glob]$ echo file{1..3}.txt
file1.txt file2.txt file3.txt
[user@host glob]$ echo file{a..c}.txt
filea.txt fileb.txt filec.txt
[user@host glob]$ echo file{a,b}{1,2}.txt
filea1.txt filea2.txt fileb1.txt fileb2.txt
[user@host glob]$ echo file{a{1,2},b,c}.txt
filea1.txt filea2.txt fileb.txt filec.txt

expansion de tilde:

el caracter tilde(~) coincide con el directorio de inicio del usuario actual, si se logra una coicidencia reemplaza la cadena con la ruta absoluta al directorio de inicio de ese usuario. Si ningun nombre de usuario coincide, la shell empleara la propia tilde seguida de la cadena de caracteres.

ejemplo:
[user@host glob]$ echo ~root
/root
[user@host glob]$ echo ~user
/home/user
[user@host glob]$ echo ~/glob
/home/user/glob
[user@host glob]$ echo ~nonexistinguser
~nonexistinguser


expansion de variables: una variable actua como un contenedor que almacena un valor en memoria
ejemplo:
[user@host ~]$ VARIABLENAME=value

ejemplo:
[user@host ~]$ USERNAME=operator
[user@host ~]$ echo $USERNAME
operator

para evitar errores se coloca la variable dentro de llaves

ejemplo: 
[user@host ~]$ USERNAME=operator
[user@host ~]$ echo ${USERNAME}
operator

sustitucion de comandos:

La sustitucion de comandos permite obtener un comando para reemplazar el comando mismo en la linea de comandos. La sustitucion de comandos se produce cuando un comando esta entre parentesis y precedido por un signo de dolar ($). La forma $(command) puede anidar varias expansiones de comando dentro de cada una.

ejemplo:
[user@host glob]$ echo Today is $(date +%A).
Today is Wednesday.
[user@host glob]$ echo The time is $(date +%M) minutes past $(date +%l%p).
The time is 26 minutes past 11AM.

como evitar la expansion de argumentos: para esto se utiliza la barra invertida
[user@host glob]$ echo The value of $HOME is your home directory.
The value of /home/user is your home directory.
[user@host glob]$ echo The value of \$HOME is your home directory.
The value of $HOME is your home directory.

para proteger las cadenas mas extensas se utilizan comillassimples o dobles

ejemplo:
[user@host glob]$ myhost=$(hostname -s); echo $myhost
host
[user@host glob]$ echo "***** hostname is ${myhost} *****"
***** hostname is host *****

las comillas simples interpretan literalmente todo lo que hay adentro de ellas
ejemplo:
[user@host glob]$ echo "Will variable $myhost evaluate to $(hostname -s)?"
Will variable host evaluate to host?
[user@host glob]$ echo 'Will variable $myhost evaluate to $(hostname -s)?'
Will variable $myhost evaluate to $(hostname -s)?