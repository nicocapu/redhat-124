Gestionar repositorios de software e instalar y actualizar paquetes de esos repositorios.

Resultados


Gestionar repositorios de software.

Instalar y actualizar paquetes desde repositorios.

Instalar un paquete RPM.


Con el usuario student en la máquina workstation, use el comando lab para preparar el sistema para este ejercicio.

Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start software-review
Instrucciones

En la máquina serverb, configure un repositorio de software para obtener actualizaciones. Otorgue el nombre errata al repositorio y configure el repositorio en el archivo /etc/yum.repos.d/errata.repo. Configure el archivo errata.repo para usar el repositorio http://content.example.com/rhel9.3/x86_64/rhcsa-practice/errata. No verifique las firmas de GPG.

En serverb, instale el paquete rht-system.

Por razones de seguridad, la máquina serverb no deberá ser capaz de conectarse a una impresora de papel. Puede lograrlo al eliminar el paquete cups. Cuando finalice, salga de la shell root.

El script de inicio descarga el paquete rhcsa-script-1.0.0-1.noarch.rpm en el directorio /﻿home/student en la máquina serverb.

Confirme que el paquete rhcsa-script-1.0.0-1.noarch.rpm esté disponible en serverb e instálelo con los privilegios de root. Verifique que el paquete esté instalado. Salga de la máquina serverb.

Evaluación

Con el usuario student en la máquina workstation, use el comando lab para calificar su trabajo. Corrija los errores informados y vuelva a ejecutar el comando hasta obtener un resultado satisfactorio.

[student@workstation ~]$ lab grade software-review
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish software-review