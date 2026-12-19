Descripción de la consola web
La consola web es una interfaz de gestión web para Red Hat Enterprise Linux. La interfaz está diseñada para gestionar y monitorear sus servidores y se basa en el servicio Cockpit de código abierto.

Puede usar la consola web para monitorear los registros del sistema y ver gráficos del rendimiento del sistema. Además, puede usar su explorador web para cambiar la configuración con herramientas gráficas en la interfaz de la consola web, que incluye una sesión interactiva de terminal totalmente funcional.

Habilitación de la consola web
A partir de Red Hat Enterprise Linux 7, se instala la consola web de manera predeterminada en todas las variantes de instalación, excepto en una instalación mínima. Puede usar el siguiente comando para instalar la consola web:

[root@host ~]# dnf install cockpit
Luego, habilite e inicie el servicio cockpit.socket, que ejecuta un servidor web. Este paso es necesario si necesita conectarse al sistema a través de la interfaz web.

[root@host ~]# systemctl enable --now cockpit.socket
Created symlink /etc/systemd/system/sockets.target.wants/cockpit.socket -> /usr/lib/systemd/system/cockpit.socket.
Si está usando un perfil de firewall personalizado, debe agregar el servicio cockpit a firewalld para abrir el puerto 9090 en el firewall:

[root@host ~]# firewall-cmd --add-service=cockpit --permanent
success
[root@host ~]# firewall-cmd --reload
success
Inicio de sesión en la consola web
La consola web proporciona su propio servidor web. Inicie su explorador web para iniciar sesión en la consola web.

Abra https://servername:9090 en su explorador web, donde servername es el nombre de host o dirección IP de su servidor. La consola web protege la conexión mediante una sesión de Seguridad de la capa de transporte (TLS). De manera predeterminada, el servicio cockpit instala la consola web con un certificado TLS autofirmado. Cuando se conecta a la consola web por primera vez, el explorador web probablemente muestra una advertencia de seguridad. En la página del manual cockpit-ws(8), se proporcionan instrucciones sobre cómo reemplazar el certificado TLS con uno firmado correctamente.

Para iniciar sesión en la consola web, ingrese su nombre de usuario y contraseña en la pantalla de inicio de sesión. Puede iniciar sesión con el nombre de usuario y la contraseña de cualquier cuenta local del sistema, incluido el usuario root.


Figura 14.1: Pantalla de inicio de sesión de la consola web
Haga clic en Log In.

Después de iniciar sesión, la consola web muestra el nombre de usuario en el lado izquierdo de la barra de título. El acceso predeterminado a la consola web es con derechos limitados, como puede ver en el siguiente botón Limited access y en el mensaje "La consola web se está ejecutando en modo de acceso limitado".


Figura 14.2: Barra de título del usuario sin privilegios
Si su cuenta está configurada con los privilegios adecuados, puede escalar los privilegios cambiando a acceso administrativo, haciendo clic en los botones Limited access o Turn on administrative access. Durante el proceso de aumento de privilegios, debe ingresar su contraseña. Cuando haya aumentado los privilegios, el botón Limited access cambiará a Administrative access.

Puede volver al modo de acceso limitado haciendo clic en el botón Administrative access y luego en el botón Limit access en la ventana emergente que aparece.


Figura 14.3: Barra de título del usuario con privilegios
Cambiar contraseñas en la consola web
Puede cambiar su propia contraseña cuando está conectado a la consola web. Haga clic en el botón Accounts en la barra de navegación. Haga clic en la etiqueta de su cuenta para abrir la página de detalles de la cuenta.


Figura 14.4: Cuentas de usuario
Como usuario sin privilegios, solo puede configurar o restablecer su contraseña y administrar claves SSH públicas. Para configurar o restablecer su contraseña, haga clic en el botón Set password.


Figura 14.5: Detalles de la cuenta de usuario
Ingrese su información en los campos Old password, New password y Confirm new password. Haga clic en el botón Set password para activar la contraseña nueva.


Figura 14.6: Configuración y restablecimiento de contraseñas
Solución de problemas con la consola web
La consola web es una poderosa herramienta de solución de problemas. Puede monitorear las estadísticas del sistema en tiempo real, inspeccionar los registros del sistema y cambiar a una sesión de terminal dentro de la consola web para recopilar información adicional de la interfaz de línea de comandos.

Monitoreo de estadísticas del sistema en tiempo real
Haga clic en el botón Overview en la barra de navegación para ver información sobre el sistema, como su tipo de hardware, sistema operativo, nombre de host y más. Si ha iniciado sesión como usuario sin privilegios, verá toda la información, pero no modificará ningún valor. En la siguiente imagen, se muestra la página Overview.


Figura 14.7: Página de Descripción general del usuario sin privilegios
Haga clic en View details and history en la página Overview para ver detalles del rendimiento actual del sistema, como la actividad de la CPU, el uso de memoria, las E/S del disco y el uso de la red.


Figura 14.8: Indicadores de rendimiento del sistema del usuario sin privilegios
Inspección y filtrado de eventos de Syslog
En la sección Logs de la barra de navegación, se proporciona acceso a herramientas de análisis para los registros del sistema. Puede usar los menús de desplazamiento en la página para filtrar los mensajes de registro por un rango de fechas de registro, por nivel de prioridad o ambos. La consola web usa la fecha actual como predeterminada, pero puede hacer clic en el menú de fecha y seleccionar un rango de fechas. De manera similar, el menú Priority proporciona opciones que van desde Debug and above (el nivel más bajo) hasta condiciones de gravedad más específicas, como Alert and above o Error and above.


Figura 14.9: Selecciones de gravedad de registro
Haga clic en una fila para ver los detalles del informe de registro. En el siguiente ejemplo, observe la primera fila que informa sobre un mensaje de registro de sudo.


Figura 14.10: Selección de entrada de registro
En el siguiente ejemplo se muestran los detalles que se visualizan en la consola web cuando hace clic en la fila sudo. Los detalles del informe incluyen la entrada de registro seleccionada (sudo), la fecha, hora, prioridad y tipo de syslog de la entrada de registro y el nombre de host del sistema que informó el mensaje de registro.


Figura 14.11: Detalles de la entrada de registro
Ejecución de comandos desde una sesión de terminal
El botón Terminal en la barra de navegación proporciona acceso a una sesión de terminal totalmente funcional dentro de la interfaz de la consola web. En este terminal de la consola web, puede ejecutar comandos arbitrarios para gestionar y trabajar con el sistema y para tareas que no son compatibles con las otras herramientas de la consola web.

En la siguiente imagen, se muestran ejemplos de comandos para recopilar información adicional. Por ejemplo, enumerar el contenido del directorio /var/log proporciona recordatorios de los archivos de registro que pueden tener información valiosa. El comando id proporciona información, como la pertenencia a un grupo, que puede ayudar a solucionar los problemas de restricciones de acceso a los archivos. El comando ps au proporciona una vista de los procesos que se ejecutan en el terminal y el usuario asociado con el proceso.


Figura 14.12: Solución de problemas de sesión de terminal sin privilegios
Creación de informes de diagnóstico
Un informe de diagnóstico es una recopilación de detalles de configuración, información del sistema e información de diagnóstico de un sistema Red Hat Enterprise Linux. Los datos recopilados en el informe incluyen los registros del sistema y la información de depuración que puede usar para solucionar problemas.

Para generar un informe de diagnóstico, inicie sesión en la consola web como usuario privilegiado. Haga clic en el botón Diagnostic Reports en la barra de navegación para abrir la página que crea estos informes. Haga clic en el botón Create report para generar un nuevo informe de diagnóstico.


Figura 14.13: Creación de un informe de diagnóstico
Después de unos minutos, la interfaz, muestra Done! cuando el informe está completo. Haga clic en el botón Download report para guardar el informe en su sistema local.


Figura 14.14: Descarga de un informe completo
Haga clic en Save File y complete el proceso.

Gestión de servicios del sistema con la consola web
Como usuario privilegiado en la consola web, puede detener, iniciar, habilitar y reiniciar los servicios del sistema. Además, puede configurar interfaces de red, configurar servicios de firewall, administrar cuentas de usuario y más.

Opciones de cierre del sistema
En la consola web, puede reiniciar o apagar el sistema. Para acceder a las opciones de energía del sistema, inicie sesión en la consola web como usuario privilegiado. Haga clic en el botón Overview, en la barra de navegación, para acceder a las opciones de cierre del sistema.

Desde el menú de arriba a la derecha, seleccione la opción adecuada para reiniciar o apagar un sistema.


Figura 14.15: Opciones de cierre del sistema
Control de servicios del sistema en ejecución
Puede iniciar, habilitar, deshabilitar y detener servicios con herramientas gráficas en la consola web. Haga clic en el botón Services en la barra de navegación para acceder a la página inicial de servicios de la consola web. La página Services muestra la pestaña de servicios del sistema de manera predeterminada. Puede cambiar a Targets o Sockets haciendo clic en la pestaña correspondiente. Use la barra de búsqueda o desplácese por la página para seleccionar el servicio que desea gestionar.

En el siguiente ejemplo, seleccione la fila atd.service para abrir la página de administración de servicios.


Figura 14.16: Servicios: vista inicial
Haga clic en los botones Stop, Restart o Disallow running (mask) según corresponda para gestionar el servicio. En esta vista, el servicio ya se está ejecutando. Para ver información adicional relacionada con el servicio, haga clic en cualquiera de los enlaces seleccionados o desplácese por los registros de servicio, que se muestran debajo de la sección de administración de servicios.


Figura 14.17: Servicios: detalles de servicio e interfaz de administración
Configuración de interfaces de red y firewall
Para gestionar las reglas de firewall y las interfaces de red, haga clic en el botón Networking en la barra de navegación. En el siguiente ejemplo, se muestran cómo recopilar información sobre las interfaces de red y cómo gestionarlas.


Figura 14.18: Redes: vista inicial
Haga clic en el nombre de interfaz adecuado en la sección Interfaces para acceder a la página de administración. En este ejemplo, la interfaz eth0 está seleccionada. En la parte superior de la página de administración, se muestra la actividad del tráfico de red para el dispositivo seleccionado. Desplácese hacia abajo para ver los ajustes de configuración y las opciones de administración.


Figura 14.19: Redes: detalles de la interfaz
Para modificar o agregar opciones de configuración a una interfaz, haga clic en los enlaces seleccionados para la configuración deseada. En este ejemplo, el enlace IPv4 muestra una única dirección IP y máscara de red, 172.25.250.9/24, para la interfaz de red eth0. Para agregar una dirección IP adicional a la interfaz de red eth0, haga clic en el enlace edit.

Haga clic en el símbolo + a la derecha de la selección de lista Manual para agregar una dirección IP. Ingrese una dirección IP y una máscara de red en los campos correspondientes. Haga clic en Apply para activar la nueva configuración.


Figura 14.20: Adición de una dirección IP a una interfaz existente
La pantalla vuelve automáticamente a la página de administración de la interfaz, donde puede confirmar la nueva dirección IP.


Figura 14.21: Confirmación de la nueva dirección IP
Administración de cuentas de usuario
Como usuario privilegiado, puede crear cuentas de usuario en la consola web. Haga clic en Accounts en la barra de navegación para ver las cuentas existentes. Haga clic en Create new account para abrir la página de gestión de cuentas.


Figura 14.22: Cuentas de usuario existentes
Ingrese la información para la nueva cuenta y haga clic en Create (Crear).


Figura 14.23: Creación de una cuenta
La pantalla revierte automáticamente a la página de gestión de la cuenta, donde puede confirmar la nueva cuenta de usuario.


Figura 14.24: Página de gestión de la cuenta