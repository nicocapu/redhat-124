Este comando garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start software-dnf
Instrucciones

Desde workstation, abra una sesión de SSH en la máquina servera con el usuario student. Use el comando sudo -i para cambiar al usuario root.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#
Busque un paquete específico.

Intente ejecutar el comando nmap. Se le indicará que no está instalado.

[root@servera ~]# nmap
-bash: nmap: command not found
Use el comando dnf search para buscar paquetes con nmap como parte de su nombre o resumen.

[root@servera ~]# dnf search nmap
...output omitted...
========================= Name Exactly Matched: nmap ==========================
nmap.x86_64 : Network exploration tool and security scanner
======================== Name & Summary Matched: nmap =========================
nmap-ncat.x86_64 : Nmap's Netcat replacement
Use el comando dnf info para obtener más información acerca del paquete nmap.

[root@servera ~]# dnf info nmap
...output omitted...
Available Packages
Name         : nmap
Epoch        : 3
Version      : 7.91
Release      : 10.el9
...output omitted...
Use el comando dnf install para instalar el paquete nmap.

[root@servera ~]# dnf install nmap
...output omitted...
Dependencies resolved.
===============================================================================
 Package
        Arch     Version            Repository                            Size
===============================================================================
Installing:
 nmap   x86_64   3:7.91-10.el9      rhel-9.0-for-x86_64-appstream-rpms   5.6 M

Transaction Summary
===============================================================================
Install  1 Package

Total download size: 5.6 M
Installed size: 24 M
Is this ok [y/N]: y
...output omitted...
Complete!
Quite paquetes.

Use el comando dnf remove para eliminar el paquete nmap, pero responda con no cuando se le solicite. ¿Cuántos paquetes se quitan?

[root@servera ~]# dnf remove nmap
Dependencies resolved.
===============================================================================
 Package
        Arch     Version           Repository                             Size
===============================================================================
Removing:
 nmap   x86_64   3:7.91-10.el9     @rhel-9.0-for-x86_64-appstream-rpms    24 M

Transaction Summary
===============================================================================
Remove  1 Package

Freed space: 24 M
Is this ok [y/N]: n
Operation aborted.
Use el comando dnf remove para eliminar el paquete tar, pero responda con no cuando se le solicite. ¿Cuántos paquetes se quitan?

[root@servera ~]# dnf remove tar
...output omitted...
Dependencies resolved.
===============================================================================
 Package        Arch   Version       Repository                           Size
===============================================================================
Removing:
 tar            x86_64 2:1.34-3.el9  @System                             3.0 M
Removing dependent packages:
 cockpit        x86_64 264-1.el9     @rhel-9.1-for-x86_64-baseos-rpms     57 k
 cockpit-system noarch 264-1.el9     @System                             3.3 M
...output omitted...

Transaction Summary
===============================================================================
Remove  12 Packages

Freed space: 48 M
Is this ok [y/N]: n
Operation aborted.
Recopile información sobre el grupo de componentes de "Herramientas de seguridad" e instálelo en servera.

Use el comando dnf group list para enumerar todos los grupos de componentes disponibles.

[root@servera ~]# dnf group list
Use el comando dnf group info para obtener más información acerca del grupo de componentes Security Tools, incluida una lista de paquetes incluidos.

[root@servera ~]# dnf group info "Security Tools"
...output omitted...
Group: Security Tools
 Description: Security tools for integrity and trust verification.
 Default Packages:
   scap-security-guide
 Optional Packages:
   aide
   hmaccalc
   openscap
   openscap-engine-sce
   openscap-utils
   scap-security-guide-doc
   scap-workbench
   tpm2-tools
   tss2
   udica
Use el comando dnf group install para instalar el grupo de componentes Security Tools.

[root@servera ~]# dnf group install "Security Tools"
...output omitted...
Dependencies resolved.
===============================================================================
 Package         Arch   Version       Repository                          Size
===============================================================================
Installing group/module packages:
 scap-security-guide
                 noarch 0.1.60-5.el9  rhel-9.0-for-x86_64-appstream-rpms 683 k
Installing dependencies:
 openscap        x86_64 1:1.3.6-3.el9 rhel-9.0-for-x86_64-appstream-rpms 2.0 M
...output omitted...

Transaction Summary
===============================================================================
Install  5 Packages

Total download size: 3.0 M
Installed size: 94 M
Is this ok [y/N]: y
...output omitted...
Installed:
  openscap-1:1.3.6-3.el9.x86_64
  openscap-scanner-1:1.3.6-3.el9.x86_64
  scap-security-guide-0.1.60-5.el9.noarch
  xmlsec1-1.2.29-9.el9.x86_64
  xmlsec1-openssl-1.2.29-9.el9.x86_64

Complete!
Explore el historial y las opciones de anulación del comando dnf.

Use el comando dnf history para mostrar el historial de dnf reciente.

[root@servera ~]# dnf history
ID     | Command line             | Date and time    | Action(s)      | Altered
-------------------------------------------------------------------------------
     3 | group install Security T | 2022-03-24 15:23 | Install        |    6
     2 | install nmap             | 2022-03-24 15:12 | Install        |    1
     1 | -y install @base firewal | 2022-03-03 04:47 | Install        |  156 EE
En su sistema, es probable que el historial sea diferente.

Use el comando dnf history info para confirmar que la última transacción sea la instalación del grupo. En el siguiente comando, reemplace el ID de transacción por el que se menciona en el paso anterior.

[root@servera ~]# dnf history info 3
Transaction ID : 3
Begin time     : Thu 24 Mar 2022 03:23:56 PM EDT
Begin rpmdb    : 7743aed72ac79f632442c9028aafd2499a1591f92a660b3f09219b422ca95f02
End time       : Thu 24 Mar 2022 03:23:58 PM EDT (2 seconds)
End rpmdb      : 20c4f0215388b7dca9a874260784b1e5cf9bc142da869967269e3d84dd0f789d
User           : Student User <student>
Return-Code    : Success
Releasever     : 9
Command Line   : group install Security Tools
Comment        :
Packages Altered:
    Install openscap-1:1.3.6-3.el9.x86_64           @rhel-9.0-for-x86_64-appstream-rpms
    Install openscap-scanner-1:1.3.6-3.el9.x86_64   @rhel-9.0-for-x86_64-appstream-rpms
...output omitted...
Use el comando dnf history undo para eliminar el conjunto de paquetes que se instalaron cuando se instaló el paquete nmap. En su sistema, busque el ID de transacción correcto de la salida del comando dnf history y luego, use ese ID en el siguiente comando.

[root@servera ~]# dnf history undo 2
Regrese al sistema workstation con el usuario student.

[root@servera ~]# exit
logout
[student@servera ~]$ exit
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish software-dnf