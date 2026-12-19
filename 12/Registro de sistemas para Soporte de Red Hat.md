Beneficios de una suscripción Red Hat
Red Hat proporciona acceso a repositorios de software a través de Red Hat Content Delivery Network (CDN) con un modelo basado en suscripción. Los repositorios de software proporcionan paquetes que se actualizan periódicamente, incluidos los parches de seguridad, las correcciones de errores y las mejoras.

Los clientes con suscripciones activas pueden acceder a los repositorios de contenido de Red Hat para instalar nuevos paquetes de software y mantenerse actualizados con las últimas actualizaciones. Además de las actualizaciones de software, una suscripción activa proporciona a los clientes recursos técnicos, como los laboratorios del Portal de clientes, las soluciones de la base de conocimientos, la documentación, Red Hat Insights y la experiencia en soporte.

En 2024, Red Hat adoptó un modelo de suscripción denominado Simple Content Access (SCA). Con este modelo de suscripción basado en el acceso, se aplica la existencia de una suscripción válida por organización, lo que elimina la necesidad de adjuntar suscripciones a nivel de sistema. El nuevo modelo reduce la complejidad de las herramientas y la gestión de las suscripciones. Como parte de esta migración, los servicios de suscripción orientados al cliente se trasladaron del Portal de clientes de Red Hat (https://access.redhat.com) a la Consola de nube híbrida de Red Hat (https://console.redhat.com). La consola de nube híbrida ofrece una experiencia unificada para la gestión de sistemas y una mayor integración con Red Hat Insights.

Registro de un sistema RHEL
Puede usar diferentes opciones para registrar un sistema en el servicio de suscripción a Red Hat. Por ejemplo, puede usar la consola web gráfica de RHEL o las herramientas de la línea de comandos, como la configuración de hosts remotos (rhc) o el gestor de suscripciones (subscription-manager).

Puede usar estas herramientas para realizar las siguientes acciones con sus sistemas:

Registrar un sistema para asociarlo con la cuenta de Red Hat que tiene una suscripción activa. Durante el registro, el sistema recibe certificados de identidad únicos para la autenticación en el servicio de suscripciones de Red Hat.

Habilitar repositorios adicionales para proporcionar acceso a paquetes de software según sea necesario. Los repositorios predeterminados se habilitan automáticamente para los productos instalados, lo que proporciona acceso inmediato al contenido.

Revisar y rastrear derechos disponibles o consumidos en la página Subscription Inventory de la consola de la nube híbrida.

Opcionalmente, regístrese en Red Hat Insights para realizar análisis predictivos y resolver problemas de forma proactiva.

Registrar un sistema con la herramienta rhc
La herramienta de línea de comandos rhc está disponible para registrar sistemas RHEL 8.8 y posteriores. De manera predeterminada, la herramienta rhc habilita tres funciones: content, analytics y remote-management. Estas características permiten que su sistema acceda a los repositorios de contenido y habilita los servicios de análisis y remediación de Red Hat Insights con un solo comando.

Para usar la herramienta rhc, debe autenticarse con una cuenta de Red Hat que tenga una suscripción válida. Además, debe tener acceso de root en el sistema para poder registrarlo.

[root@host ~]# rhc connect
Connecting host.example.com to Red Hat.
This might take a few seconds.

Username: red-hat-username
Password: red-hat-password

● Connected to Red Hat Subscription Management
● Connected to Red Hat Insights
● Activated the Remote Host Configuration daemon

Successfully connected to Red Hat!

Manage your connected systems: https://red.ht/connector
Uso de una clave de activación con la herramienta rhc
Para registrar un sistema de forma segura y automatizada, use el comando rhc connect junto con una clave de activación y el identificador de su organización (identificador numérico). Este método es más seguro que proporcionar nombres de usuario y contraseñas personales.

Una clave de activación es un token de autenticación previamente compartido que puede crear y gestionar en la consola de nube híbrida. En el panel, haga clic en Insights for RHEL y, luego, en Inventory → System Configuration → Activation Keys.

Cuando crea una clave de activación, tiene la opción de asociar la clave con la última versión de RHEL o bloquear la clave a una versión anterior específica. Opcionalmente, también puede definir el propósito del sistema, que es un mecanismo de etiquetado para ayudar a identificar hosts en el inventario más adelante. También puede definir repositorios adicionales para la clave de activación, lo que puede simplificar aún más la configuración de un sistema durante el registro.

En el siguiente ejemplo, se muestra cómo usar una clave de activación con el comando rhc.

[root@host ~]# rhc connect --activation-key=<activation_key_name> \
--organization=<organization_ID>
...output omitted...
Successfully connected to Red Hat!

Manage your connected systems: https://red.ht/connector
Anular el registro de un sistema con la herramienta rhc
Para anular el registro de su sistema, use el comando rhc disconnect:

[root@host ~]# rhc disconnect
Disconnecting host.example.com from Red Hat.
This might take a few seconds.

● Deactivated the Remote Host Configuration daemon
● Disconnected from Red Hat Insights
● Disconnected from Red Hat Subscription Management

Manage your connected systems: https://red.ht/connector
Registrar un sistema con la herramienta subscription-manager
El comando rhc es la herramienta preferida para registrar sistemas, pero el comando rhc no está disponible para RHEL 8.7 o versiones anteriores. Como alternativa, puede usar el comando subscription-manager para registrar sus sistemas. La herramienta subscription-manager también es útil en los casos en los que desea habilitar el acceso al repositorio sin conectarse a Red Hat Insights.

Debido a la transición a Simple Content Access, el registro de un sistema mediante el uso de la herramienta subscription-manager se logra en un solo paso:

[root@host ~]# subscription-manager register
Registering to: subscription.rhsm.redhat.com:443/subscription
Username: red-hat-username
Password: red-hat-password
The system has been registered with ID: 686c73e1-3780...
The registered system name is: host.example.com
Si ha creado una clave de activación en la consola de nube híbrida, puede usarla para registrar su sistema sin usar su nombre de usuario y contraseña:

[root@host ~]# subscription-manager register \
--activationkey <activation_key_name> --org <organization_ID>
The system has been registered with ID: 361d5774-76e0...
The registered system name is: host.example.com
Para verificar el estado de registro de su sistema, puede usar el comando subscription-manager status:

[root@host ~]# subscription-manager status
+-------------------------------------------+
   System Status Details
+-------------------------------------------+
Overall Status: Disabled
Content Access Mode is set to Simple Content Access. This host has access to content, regardless of subscription status.

System Purpose Status: Disabled
Para verificar el uso de la suscripción, debe visitar la consola de nube híbrida porque la herramienta subscription-manager ya no informa el uso de derechos por sistema.

El comando subscription-manager no puede conectar su sistema a Red Hat Insights. Después del registro, puede usar el comando insights-client para habilitar Red Hat Insights:

[root@host ~]# insights-client --register
Successfully registered host host.example.com
Automatic scheduling for Insights has been enabled.
Starting to collect Insights data for host.example.com
Writing RHSM facts to /etc/rhsm/facts/insights-client.facts ...
Uploading Insights data.
Successfully uploaded report from host.example.com to account 606...
View the Red Hat Insights console at https://console.redhat.com/insights/
Configuración de atributos de propósito del sistema
El propósito del sistema es un mecanismo de etiquetado opcional que ayuda a filtrar su inventario. Puede establecer los siguientes atributos y valores con el comando subscription-manager:

Rol

Red Hat Enterprise Linux Server

Red Hat Enterprise Linux Workstation

Nodo de cómputo de Red Hat Enterprise Linux

Acuerdo de nivel de servicio

Premium

Standard

Self-Support

Uso

Producción

Desarrollo/Prueba

Recuperación ante desastres

Use el comando subscription-manager syspurpose para establecer los atributos de propósito del sistema relevantes:

[root@host ~]# subscription-manager syspurpose role \
--set 'Red Hat Enterprise Linux Workstation'
...output omitted...
role set to "Red Hat Enterprise Linux Workstation".

[root@host ~]# subscription-manager syspurpose service-level \
--set 'Premium'
service_level_agreement set to "Premium".

[root@host ~]# subscription-manager syspurpose usage \
--set 'Development/Test'
usage set to "Development/Test".
El subcomando syspurpose también admite la opción --list a fin de ayudar a enumerar los valores disponibles para cada atributo. Por ejemplo, el siguiente comando verifica la lista de valores disponibles para el atributo usage:

[root@host ~]# subscription-manager syspurpose usage --list
+-------------------------------------------+
               Available usage
+-------------------------------------------+
 - Development/Test
Anular el registro de un sistema con la herramienta subscription-manager
Con la herramienta subscription-manager, eliminar un registro es un proceso de un solo paso:

[root@host ~]# subscription-manager unregister
Unregistering from: subscription.rhsm.redhat.com:443/subscription
System has been unregistered.
Registrar un sistema con la consola web de RHEL
Si prefiere una interfaz de usuario gráfica a las herramientas de la línea de comandos, la consola web de RHEL es una buena alternativa. Para registrar un sistema con la consola web, debe iniciar sesión como usuario privilegiado. Haga clic en Subscriptions para ver el estado actual de su suscripción y la lista de productos instalados.


Figura 12.1: Descripción general de la consola web
Para iniciar el proceso de registro, haga clic en Register en la sección Overview.


Figura 12.2: Registro de la consola web
En el cuadro de diálogo Register System, proporcione el nombre de usuario y la contraseña de su cuenta de Red Hat y haga clic en Register para registrarse en el sistema. De manera alternativa, en lugar de proporcionar un nombre de usuario y una contraseña, puede proporcionar una clave de activación junto con un identificador de organización. De manera predeterminada, se preselecciona el registro en Red Hat Insights.

Registro de un sistema durante la instalación
Si está implementando RHEL 9 en una máquina virtual o bare-metal, el instalador de Anaconda puede registrar su sistema objetivo antes de que comience la instalación del paquete. En la interfaz interactiva de Anaconda, haga clic en Connect to Red Hat para acceder al cuadro de diálogo de registro.


Figura 12.3: Resumen del instalador de Anaconda
Puede autenticarse con un nombre de usuario y una contraseña, o con una clave de activación. Opcionalmente, también puede establecer el propósito del sistema y registrarse en Red Hat Insights.


Figura 12.4: Registro del instalador de Anaconda
Si desea registrar su sistema como parte de una instalación Kickstart automatizada, puede usar el comando rhsm de Kickstart. Tenga en cuenta que el comando rhsm de Kickstart requiere una clave de activación y un identificador de organización.

Inspección de certificados de identidad
El sistema registrado almacena varios certificados en el directorio /etc/pki.

Los certificados /etc/pki/product-default
Identifique los productos de Red Hat que están instalados en el sistema.

El certificado /etc/pki/consumer y el par de claves
Identifica el sistema.

El certificado /etc/pki/entitlement y el par de claves
Autentica el sistema en los repositorios.

Puede usar el comando rct cat-cert para inspeccionar los certificados con más detalle:

[root@host ~]# rct cat-cert /etc/pki/product-default/479.pem

+-------------------------------------------+
	Product Certificate
+-------------------------------------------+

Certificate:
	Path: /etc/pki/product-default/479.pem
	Version: 1.0
	Serial: 12750047592154747826
	Start Date: 2023-01-18 17:26:16+00:00
	End Date: 2043-01-18 17:26:16+00:00

...output omitted...

Product:
	ID: 479
	Name: Red Hat Enterprise Linux for x86_64
	Version: 9.3
	Arch: x86_64
	Tags: rhel-9,rhel-9-x86_64
	Brand Type:
	Brand Name: