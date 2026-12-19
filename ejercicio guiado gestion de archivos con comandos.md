iniciar:

[student@workstation ~]$ lab start files-manage

1. Inicie sesion en la maquina servera con el usuario student. En el directorio de inicio del usuario student, cree tres subdirectorios: Music, Pictures y Videos.
    1.1 Use el comando ssh para iniciar sesion en la maquina servera con el usuario student. Los sistemas se configuran a fin de que usen claves SSH para la autenticacion, por lo que no se necesita una contrasena.

[student@workstation ~]$ ssh student@servera

    1.2 En el directorio de inicio del usuario student, use el comando mkdir para crear tres subdirectorios: Music, Pictures y Videos.
2. Use el comando touch para crear conjuntos de archivos de practica vacios para usar durante este trabajo de laboratorio. En cada conjunto, reemplace X con los numeros del 1 al 6.

Cree seis archivos con nombres como songX.mp3.

Cree seis archivos con nombres como snapX.jpg.

Cree seis archivos con nombres como filmX.avi.

3. Mueva los archivos de canciones (extension.mp3) al directorio Music, los archivos de instantaneas (extension.jpg) al directorio Pictures y los archivos de peliculas (extension.avi) al directorio Videos.

4. Cree tres subdirectorios para organizar sus archivos y nombre los subdirectorios friends, family y work. Use un solo comando para crear los tres subdirectorios al mismo tiempo.

5. Copie los archivos que contengan numeros 1 y 2 en el directorio friends y los archivos que contengan numeros 3 y 4 en el directorio family. Tenga en cuenta que esta haciendo copias; por lo tanto, los archivos originales permaneceran en sus ubicaciones originales una vez que complete el paso.

Cuando copie archivos de varias ubicaciones a una sola ubicacion, Red Hat recomienda que pase al directorio de destino antes de copiar los archivos. Use la sintaxis de ruta mas simple, ya sea absoluta o relativa, para llegar al origen de cada tarea de gestion de archivos.
    5.1 Copie los archivos que contengan numeros 1 y 2 en el directorio friends.
    5.2 Copie los archivos que contengan numeros 3 y 4 en el directorio family.

6. Copie los directorios family y friends y su contenido en el directorio work.

7. Las tareas del proyecto ya estan terminadas, por lo que es hora de limpiar los directorios. Use el comando rm -r para eliminar recursivamente los directorios family, friends y work, asi como su contenido.

8. Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$

finalizar:

[student@workstation ~]$ lab finish files-manage