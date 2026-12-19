1. Use el comando ssh para iniciar sesión en la máquina servera con el usuario student.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$

2. Ejecute el comando vimtutor. Lea la pantalla de bienvenida y realice la Lección 1.1.

En la presentación, las teclas de flecha del teclado ayudan a navegar por la ventana. Inicialmente, cuando el editor vi se desarrolló por primera vez, los usuarios no podían confiar en tener teclas de flecha o asignaciones de teclado que funcionaran para que las teclas de flecha movieran el cursor. Por lo tanto, vi se diseñó originalmente para mover el cursor con comandos mediante las teclas de caracteres estándar, como las agrupadas convenientemente h, j, k y l.

A continuación se incluye una manera de recordarlas:

hang atrás, jump abajo, kick arriba, leap adelante.

[student@servera ~]$ vimtutor
3. En la ventana vimtutor, realice la Lección 1.2.

En esta lección, se enseña a salir sin necesidad de conservar los cambios no deseados. Se pierden todos los cambios. A veces, es preferible perder los cambios antes que dejar un archivo vital en un estado incorrecto.

4. En la ventana vimtutor, realice la Lección 1.3.

 Vim ofrece pulsaciones de teclas rápidas y eficientes para eliminar una cantidad exacta de palabras, líneas, oraciones o párrafos. Cualquier edición es posible con la tecla x para la eliminación de un solo carácter.

5. En la ventana vimtutor, realice la Lección 1.4.

Para la mayoría de las tareas de edición, la primera tecla que se presiona es i (insertar).

6. En la ventana vimtutor, realice la Lección 1.5.

 En la lección anterior, solo se enseñó el comando i para ingresar al modo de edición. En esta lección, se demuestra el uso de otras teclas disponibles para cambiar la posición del cursor en el modo de inserción. En el modo de inserción, todo el texto escrito cambia el contenido de archivo.

7. En la ventana vimtutor, realice la Lección 1.6.

Escriba :wq para guardar el archivo y salir del editor.

8. En la ventana vimtutor, lea el Resumen de la Lección 1.

 El comando vimtutor incluye seis lecciones más de varios pasos. Estas lecciones no se asignan como parte de este curso, pero puede explorarlas para aprender más.

9. Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$