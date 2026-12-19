Este comando garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start edit-bashconfig
Instrucciones

1. Cambie la variable de shell student del usuario PS1 a [\u@\h \t \w]$ (recuerde poner el valor de PS1 entre comillas e incluir un espacio final después del símbolo de dólar). Este cambio agrega el tiempo al prompt.

1.1 Use el comando ssh para iniciar sesión en servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$

1.2 Use Vim para editar el archivo de configuración ~/.bashrc.

[student@servera ~]$ vim w/.bashrc

1.3 Agregue la variable de shell PS1 y su valor en el archivo ~/.bashrc. Establezca el valor de la variable de shell, incluido un espacio final al final, entre comillas.

...output omitted...
export PATH
PS1='[\u@\h \t \w]$ '

1.4 Salga de servera y vuelva a iniciar sesión usando el comando ssh para actualizar el prompt de comandos o ejecute el archivo ~/.bashrc con el comando source ~/.bashrc.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera 14:45:05 ~]$

2. Asigne un valor a una variable de shell local. Los nombres de las variables pueden incluir letras mayúsculas o minúsculas, dígitos y el carácter de guion bajo. Recupere el valor de la variable.

2.1 Cree una nueva variable llamada file con un valor de tmp.zdkei083. El archivo tmp.zdkei083 existe en el directorio de inicio de student.

[student@servera 14:47:05 ~]$ file=tmp.zdkei083

2.2 Recupere el valor de la variable file.

[student@servera 14:48:35 ~]$ echo $file
tmp.zdkei083

2.3 Use el nombre de la variable file y el comando ls -l para enumerar el archivo tmp.zdkei083. Use el comando rm y el nombre de la variable file para eliminar el archivo tmp.zdkei083. Verifique que se haya eliminado el archivo.

[student@servera 14:59:07 ~]$ ls -l $file
-rw-r--r--. 1 student student 0 Jan 23 14:59 tmp.zdkei083
[student@servera 14:59:10 ~]$ rm $file
[student@servera 14:59:15 ~]$ ls -l $file
ls: cannot access 'tmp.zdkei083': No such file or directory

3. Asigne un valor a la variable EDITOR. Use un comando para asignar la variable como una variable de entorno.

[student@servera 14:46:40 ~]$ export EDITOR=vim
[student@servera 14:46:55 ~]$ echo $EDITOR
vim

4. Regrese al sistema workstation con el usuario student.

[student@servera 14:47:11 ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish edit-bashconfig