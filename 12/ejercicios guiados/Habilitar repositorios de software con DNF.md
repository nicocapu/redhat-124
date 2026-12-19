Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start software-repo
Instrucciones

Use el comando ssh para iniciar sesión en el sistema servera con el usuario student. Use el comando sudo -i para cambiar al usuario root.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Configure repositorios de software en servera para obtener paquetes personalizados y actualizaciones desde la siguiente URL:

Paquetes personalizados en http://content.example.com/rhel9.3/x86_64/rhcsa-practice/rht

Actualizaciones de los paquetes personalizados en http://content.example.com/rhel9.3/x86_64/rhcsa-practice/errata

Use el comando dnf config-manager para agregar el repositorio de paquetes personalizado.

[root@servera ~]# dnf config-manager \
--add-repo "http://content.example.com/rhel9.3/x86_64/rhcsa-practice/rht"
Adding repo from: http://content.example.com/rhel9.3/x86_64/rhcsa-practice/rht
Examine el archivo de repositorio de software que el comando anterior creó en el directorio /etc/yum.repos.d. Edite el archivo /etc/yum.repos.d/content.example.com_rhel9.3_x86_64_rhcsa-practice_rht.repo y agregue el parámetro gpgcheck=0 a fin de deshabilitar la comprobación de clave GPG para el repositorio.

[content.example.com_rhel9.3_x86_64_rhcsa-practice_rht]
name=created by dnf config-manager from http://content.example.com/rhel9.3/x86_64/rhcsa-practice/rht
baseurl=http://content.example.com/rhel9.3/x86_64/rhcsa-practice/rht
enabled=1
gpgcheck=0
Cree el archivo /etc/yum.repos.d/errata.repo para habilitar el repositorio de actualizaciones con el siguiente contenido:

[rht-updates]
name=rht updates
baseurl=http://content.example.com/rhel9.3/x86_64/rhcsa-practice/errata
enabled=1
gpgcheck=0
Use el comando dnf repolist all para enumerar todos los repositorios en el sistema.

[root@servera ~]# dnf repolist all
repo id                                                repo name       status
content.example.com_rhel9.3_x86_64_rhcsa-practice_rht  created by .... enabled
...output omitted...
rht-updates                                            rht updates     enabled
Deshabilite el repositorio de software rht-updates e instale el paquete rht-system.

Use el comando dnf config-manager --disable para deshabilitar el repositorio rht-updates.

[root@servera ~]# dnf config-manager --disable rht-updates
Enumere el paquete rht-system y, luego, instálelo.

[root@servera ~]# dnf list rht-system
Available Packages
rht-system.noarch  1.0.0-1 content.example.com_rhel9.3_x86_64_rhcsa-practice_rht
[root@servera ~]# dnf install rht-system
Dependencies resolved.
================================================================================
 Package            Arch           Version                Repository       Size
================================================================================
Installing:
 rht-system         noarch         1.0.0-1               content..._rht   3.7 k
...output omitted...
Is this ok [y/N]: y
...output omitted...
Installed:
  rht-system-1.0.0-1.noarch
Complete!
Verifique que el paquete rht-system esté instalado y anote el número de versión del paquete.

[root@servera ~]# dnf list rht-system
Installed Packages
rht-system.noarch  1.0.0-1 @content.example.com_rhel9.3_x86_64_rhcsa-practice_rht
Habilite el repositorio de software rht-updates y actualice todos los paquetes de software relevantes.

Use dnf config-manager --enable para habilitar el repositorio rht-updates.

[root@servera ~]# dnf config-manager --enable rht-updates
Use el comando dnf update para actualizar todos los paquetes de software en servera.

[root@servera ~]# dnf update
Dependencies resolved.
================================================================================
 Package            Arch           Version                Repository       Size
================================================================================
Upgrading:
 rht-system         noarch         1.0.0-2                rht-updates      7.5 k
...output omitted...
Is this ok [y/N]: y
...output omitted...
Complete!
Verifique que el paquete rht-system esté actualizado y anote el número de versión del paquete.

[root@servera ~]# dnf list rht-system
Installed Packages
rht-system.noarch                      1.0.0-2              @rht-updates
Salga de servera.

[root@servera ~]# exit
logout
[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish software-repo