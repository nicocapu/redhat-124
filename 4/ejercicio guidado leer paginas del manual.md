[student@workstation ~]$ lab start help-manual

1. En workstation, vea la página del manual gedit. Vea las opciones para editar un archivo específico con gedit desde la línea de comandos.

Use una de las opciones de la página del manual gedit para abrir el archivo /home/student/manual por medio de gedit con el cursor al final del archivo.

1.1 Visualice la página del manual gedit.

1.2 En la página del manual gedit, vea las opciones para editar un archivo específico desde la línea de comandos.

Presione q para salir de la página del manual.

1.3 Use el comando gedit + para abrir el archivo manual. El número de línea que falta junto a la opción + abre un archivo que se pasó como argumento con el cursor al final de la última línea.

2. Lea la página del manual su(1).

Tenga en cuenta que cuando se omite el argumento usuario, el comando su presupone que el usuario es root. Si el comando su viene seguido por un solo guion (-), se inicia una shell de inicio de sesión secundaria. Sin el guion, el comando su crea una shell de no inicio de sesión, que coincide con el entorno actual del usuario.

Presione q para salir de la página del manual.

3. El comando man también tiene sus propias páginas de manual. Abra la página del manual del comando man(1).

Presione q para salir de la página del manual.

4. Use el comando man -f para mostrar una descripción de una línea del comando w.

5. Use el comando man -k zip para enumerar la página del manual con la información detallada sobre un archivo ZIP.

6. Use el comando man -k boot para mostrar la página del manual que contiene una lista de los parámetros que se pueden pasar al kernel durante el proceso de arranque.

7. Use el comando man -k ext4 para encontrar el comando que se usa para ajustar los parámetros del sistema de archivos ext4.

finalizar

[student@workstation ~]$ lab finish help-manual