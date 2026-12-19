Trabajo de laboratorio: Gestionar archivos desde la línea de comandos
Crear, mover y eliminar archivos y directorios usando la shell y diversas técnicas de coincidencia de nombres de archivo.

Resultados


Usar comodines para localizar y manipular archivos.


Con el usuario student en la máquina workstation, use el comando lab para preparar el sistema para este ejercicio.

Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start files-review
Instrucciones

1. Use el comando ssh para iniciar sesión en la máquina serverb con el usuario student. La configuración del sistema admite el uso de claves SSH para la autenticación.

2. Cree un nuevo directorio llamado project_plans en el directorio Documents. El directorio Documents debe colocarse en el directorio de inicio del usuario student. Cree dos archivos vacíos en el directorio project_plans llamados season1_project_plan.odf y season2_project_plan.odf.

Pista: Si el directorio ~/Documents no existe, use el comando mkdir con la opción -p para crearlo.

3. Cree conjuntos de archivos de práctica vacíos para usar en este trabajo de laboratorio. Si no reconoce inmediatamente el atajo deseado de expansión de la shell, use la solución para aprender y practicar. Use la función de autocompletado con tab de la shell para localizar los nombres de ruta de archivos. Cree 12 archivos con los nombres tv_seasonX_episodeY.ogg en el directorio /home/student. Reemplace X con el número de temporada e Y con el episodio de esa temporada, para dos temporadas de seis episodios cada una.

4. Como autor de una serie exitosa de novelas de misterio, está editando los capítulos de su próximo bestseller para publicarlos. Cree ocho archivos con los nombres mystery_chapterX.odf. Reemplace la X con los números del 1 al 8.

5. Use un solo comando para crear dos subdirectorios llamados season1 y season2 en el directorio Videos, a fin de organizar los capítulos de la serie de televisión. Mueva los episodios de la serie de televisión correspondientes a los subdirectorios de temporadas. Use solo dos comandos y especifique los destinos con la sintaxis relativa.

6. Cree una jerarquía de directorios de dos niveles con un solo comando para organizar los capítulos del libro de misterios. Cree el subdirectorio my_bestseller en el directorio Documents y el subdirectorio chapters en el nuevo directorio my_bestseller. Cree tres subdirectorios más directamente en el directorio my_bestseller con un solo comando. Nombre a estos subdirectorios editor, changes y vacation. No necesita usar el comando mkdir -p para crear elementos principales porque el directorio principal my_bestseller existe.

7. Cambie al directorio chapters. Use el atajo del directorio de inicio con tilde (~) para mover todos los capítulos del libro al directorio chapters, que ahora es el directorio actual. Use la sintaxis más simple para especificar el directorio de destino.

Quiere enviar los primeros dos capítulos al editor para la revisión. Mueva solo esos dos capítulos al directorio editor para evitar modificarlos durante la revisión. Comenzando por el subdirectorio chapters, use la expansión de llaves con un rango para especificar los nombres de archivo de los capítulos que se moverán y una ruta relativa para el directorio de destino.

 En las vacaciones, tiene la intención de escribir los capítulos 7 y 8. Use un solo comando para mover los archivos del directorio chapters al directorio vacation. Para especificar los nombres de archivo de los capítulos, use la expansión de llaves con una lista de cadenas y sin usar caracteres comodín.

8. Cambie el directorio de trabajo a ~/Videos/season2 y copie el primer episodio de la temporada al directorio vacation. Use un solo comando cd para pasar del directorio de trabajo al directorio ~/Documents/my_bestseller/vacation. Haga una lista de sus archivos. Use el argumento directorio de trabajo anterior para volver al directorio season2. (Este argumento se ejecutará correctamente si el último cambio de directorio con el comando cd se hizo solo con un comando en lugar de varios comandos cd). Desde el directorio season2, copie el archivo del episodio 2 en el directorio vacation. Use el atajo de nuevo para volver al directorio vacation.

9. Los autores de los capítulos 5 y 6 quieren experimentar con posibles cambios. Copie ambos archivos del directorio ~/Documents/my_bestseller/chapters al directorio ~/Documents/my_bestseller/changes para evitar que estos cambios modifiquen los archivos originales. Diríjase al directorio ~/Documents/my_bestseller. Use la coincidencia de patrones con corchetes para especificar qué números de capítulo deben coincidir en el argumento filename del comando cp.

10. Cambie su directorio actual al directorio changes y use el comando date +%F con sustitución de comandos para copiar el archivo mystery_chapter5.odf a un archivo nuevo que incluya la fecha completa. Use el formato de nombre mystery_chapter5_YYYY-MM-DD.odf.

Al usar el reemplazo de comando con el comando date +%s, haga otra copia de mystery_chapter5.odf y anexe la marca de tiempo actual (como el número de segundos desde la era, 1970-01-01 00:00 UTC)para garantizar un nombre de archivo único.

11. Después de una revisión adicional, usted decide que no necesita los cambios en la trama. Elimine el directorio changes.

De ser necesario, vaya al directorio changes y elimine todos los archivos del directorio. No puede eliminar un directorio mientras sea el directorio de trabajo actual.

Pase al directorio principal del directorio changes. Intente eliminar el directorio vacío con el comando rm sin la opción recursiva -r. Este intento debe fallar. Finalmente, use el comando rmdir para eliminar el directorio vacío; esta acción se ejecuta correctamente.

Cuando finalicen las vacaciones, el directorio vacation ya no será necesario. Elimínelo usando el comando rm con la opción recursiva .

Una vez que haya finalizado, regrese al directorio de inicio del usuario student.

12. Cree un enlace duro al archivo ~/Documents/project_plans/season2_project_plan.odf denominado ~/Documents/backups/season2_project_plan.odf.back. Un enlace duro evita la eliminación accidental del archivo original y mantiene actualizado el archivo de respaldo a medida que cambia el original.

Pista: Si el directorio ~/Documents/backups no existe, use el comando mkdir para crearlo.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade files-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish files-review