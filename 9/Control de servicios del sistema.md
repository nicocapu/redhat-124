# Iniciar y detener servicios

Puede iniciar, detener o recargar servicios manualmente para actualizar el servicio, actualizar el archivo de configuracion, desinstalar el servicio o gestionar manualmente un servicio que se usa con poca frecuencia.

Use el comando systemctl status para verificar el estado del servicio y saber si el servicio está ejecutandose o esta detenido.

[root@host ~]# systemctl status sshd.service
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2022-03-23 11:58:18 EDT; 2min 56s ago
...output omitted...

A continuacion, use el comando systemctl start con el usuario root (con el comando sudo si es necesario). Si ejecuta el comando systemctl start con el nombre del servicio solamente (sin el tipo de servicio), el servicio systemd busca archivos .service.

[root@host ~]# systemctl start sshd

Para detener un servicio en ejecución, use el comando systemctl con la opción stop. En los siguientes ejemplos, se muestra cómo detener el servicio sshd.service:

[root@host ~]# systemctl stop sshd.

# Reiniciar y recargar servicios

Cuando reinicia un servicio en ejecución, el servicio primero se detiene y, luego, se inicia nuevamente. Al reiniciar el servicio, el nuevo proceso obtiene un nuevo ID durante el arranque y, por lo tanto, se modifica el ID del proceso. Para reiniciar un servicio en ejecución, use el comando systemctl con la opción restart. En los siguientes ejemplos, se muestra cómo reiniciar el servicio sshd:

[root@host ~]# systemctl restart sshd.service

Algunos servicios pueden recargar sus archivos de configuración sin requerir un reinicio, lo que se denomina recarga de servicio. La recarga de un servicio no cambia el ID del proceso asociado con diversos procesos del servicio. Para volver a cargar un servicio en ejecución, use el comando systemctl con la opción reload. En el siguiente ejemplo, se muestra cómo volver a cargar el servicio sshd.service después de modificar la configuración:

[root@host ~]# systemctl reload sshd.service

En caso de que no esté seguro de si el servicio cuenta con la funcionalidad para volver a cargar los cambios del archivo de configuración, use el comando systemctl con la opción reload-or-restart. El comando vuelve a cargar los cambios de configuración si la función de recarga está disponible. De lo contrario, el comando reinicia el servicio para implementar los nuevos cambios de configuración:

[root@host ~]# systemctl reload-or-restart sshd.service

# Enumeracion de dependencias de la unidad

Algunos servicios requieren que otros servicios se ejecuten primero, lo que hace que se creen dependencias de los otros servicios. Otros servicios se inician solo a demanda, en lugar de hacerlo en el arranque. En ambos casos, los comandos systemd y systemctl inician los servicios según sea necesario, ya sea para resolver la dependencia o para iniciar un servicio que se usa con poca frecuencia. Por ejemplo, si el servicio de impresión (CUPS) no se está ejecutando, y se coloca un archivo en el directorio de la cola de impresión, el sistema iniciará los daemons o comandos relacionados con CUPS para ejecutar la tarea de impresión.

[root@host ~]# systemctl stop cups.service
Warning: Stopping cups, but it can still be activated by:
  cups.path
  cups.socket

Sin embargo, para detener todos los servicios de impresión en un sistema, debe detener las tres unidades. Al deshabilitar el servicio, se deshabilitarán las dependencias.

Con el comando systemctl list-dependencies UNIT, se visualiza una asignación de jerarquía de las dependencias para iniciar la unidad de servicio. Para enumerar dependencias inversas (unidades que dependen de la unidad especificada), use la opción --reverse con el comando.

[root@host ~]# systemctl list-dependencies sshd.service
sshd.service
● ├─system.slice
● ├─sshd-keygen.target
● │ ├─sshd-keygen@ecdsa.service
● │ ├─sshd-keygen@ed25519.service
● │ └─sshd-keygen@rsa.service
● └─sysinit.target
...output omitted...

# Enmascarar servicios y quitar máscara de servicios

En ocasiones, es posible que algunos servicios instalados en su sistema entren en conflicto unos con otros. Por ejemplo, existen muchas formas de gestionar los servidores de correo (los servicios postfix y sendmail ). Enmascarar un servicio evita que un administrador inicie accidentalmente un servicio que se encuentra en conflicto con otros servicios. El enmascaramiento crea un enlace en los directorios de configuración al archivo /dev/null, el cual impide que el servicio se inicie. Para enmascarar un servicio, use el comando systemctl con la opción mask.

[root@host ~]# systemctl mask sendmail.service
Created symlink /etc/systemd/system/sendmail.service → /dev/null.

Luego, verifique el estado del servicio con el comando systemctl list-unit-files:

[root@host ~]# systemctl list-unit-files --type=service
UNIT FILE                                   STATE
...output omitted...
sendmail.service                            masked
...output omitted...

El intento de iniciar una unidad de servicio enmascarada falla y arroja la siguiente salida:

[root@host ~]# systemctl start sendmail.service
Failed to start sendmail.service: Unit sendmail.service is masked.

Use el comando systemctl unmask para desenmascarar la unidad de servicio.

[root@host ~]# systemctl unmask sendmail
Removed /etc/systemd/system/sendmail.service.

Importante:
Usted, u otro archivo de unidad, pueden iniciar manualmente un servicio deshabilitado, pero no se inicia automáticamente en el arranque. Un servicio enmascarado no se inicia de forma manual ni automática.

# Habilitar servicios para que se inicien o se detengan en el arranque
El inicio de un servicio en un sistema en funcionamiento no garantiza que el servicio se inicie automaticamente cuando se vuelva a arrancar el sistema. De manera similar, detener un servicio en un sistema en funcionamiento no evita que se reinicie cuando se vuelva a arrancar el sistema. Si crea enlaces en los directorios de configuracion de systemd, habilita la opcion para que el servicio se inicie en el arranque. Puede crear o eliminar estos enlaces mediante el comando systemctl con la opcion enable o disable.

[root@root ~]# systemctl enable sshd.service
Created symlink /etc/systemd/system/multi-user.target.wants/sshd.service → /usr/lib/systemd/system/sshd.service.

Este comando crea un enlace simbólico desde el archivo de la unidad de servicio, normalmente en el directorio /usr/lib/systemd/system, que se conecta con la ubicación en el disco donde el comando systemd busca archivos, que se encuentran en el directorio /etc/systemd/system/TARGETNAME.target.wants. La habilitación de un servicio no inicia el servicio en la sesión actual. Para iniciar el servicio y habilitarlo para que se inicie automáticamente durante el arranque, ejecute los comandos systemctl start y systemctl enable, o use el comando systemctl enable --now equivalente.

[root@root ~]# systemctl enable --now sshd.service
Created symlink /etc/systemd/system/multi-user.target.wants/sshd.service → /usr/lib/systemd/system/sshd.service.

Para deshabilitar el servicio para que no se inicie automáticamente, use el comando systemctl disable que quita el enlace simbólico creado al habilitar un servicio. La desactivación de un servicio no detiene el servicio si se está ejecutando actualmente. Para deshabilitar y detener un servicio, puede ejecutar ambos comandos systemctl stop y systemctl disable, o use el comando equivalente systemctl disable --now.

[root@host ~]# systemctl disable --now sshd.service
Removed /etc/systemd/system/multi-user.target.wants/sshd.service.

Para verificar si el servicio está habilitado o deshabilitado, use el comando systemctl is-enabled.

[root@host ~]# systemctl is-enabled sshd.service
enabled

# Resumen de comandos systemctl

Puede iniciar y detener los servicios en un sistema en funcionamiento, y habilitarlos o deshabilitarlos para que se inicien automáticamente durante el proceso de arranque.

Tabla 9.3. Comandos útiles para la gestión de servicios

Comando /	Tarea
systemctl status UNIT /	Ver información detallada sobre el estado de una unidad.
systemctl stop UNIT /	Detener un servicio en un sistema en funcionamiento.
systemctl start UNIT /	Iniciar un servicio en un sistema en funcionamiento.
systemctl restart UNIT /	Reiniciar un servicio en un sistema en funcionamiento.
systemctl reload UNIT /	Volver a cargar el archivo de configuración de un servicio en ejecución.
systemctl mask UNIT	/ Deshabilitar el inicio (tanto manual como durante el proceso de arranque) de un servicio.
systemctl unmask UNIT /	Poner un servicio enmascarado a disposición.
systemctl enable UNIT /	Configurar un servicio para que se inicie durante el proceso de arranque. Use la opción --now para iniciar también el servicio.
systemctl disable UNIT /	Deshabilitar el inicio de un servicio durante el proceso de arranque. Use la opción --now para detener también el servicio.

