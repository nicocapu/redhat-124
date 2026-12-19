Este comando prepara su entorno y garantiza que estén disponibles todos los recursos requeridos.

[student@workstation ~]$ lab start services-control
Instrucciones

Inicie sesión en la máquina servera con el usuario student y cambie al usuario root.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]#

Reinicie y recargue el servicio sshd y observe los resultados.

Muestre el estado del servicio sshd. Tenga en cuenta el ID del proceso del daemon sshd. Presione q para salir del comando.

[root@servera ~]# systemctl status sshd
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-05-19 04:04:45 EDT; 16min ago
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 784 (sshd)
      Tasks: 1 (limit: 10799)
     Memory: 6.6M
...output omitted...

Reinicie el servicio sshd y visualice el estado. En este ejemplo, el ID de proceso del daemon cambia de 784 a 1193. Presione q para salir del comando.

[root@servera ~]# systemctl restart sshd
[root@servera ~]# systemctl status sshd
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-05-19 04:21:40 EDT; 5s ago
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1193 (sshd)
      Tasks: 1 (limit: 10799)
     Memory: 1.7M
...output omitted...

Vuelva a cargar el servicio sshd y visualice el estado. El ID del proceso del daemon no se modifica. Presione q para salir del comando.

[root@servera ~]# systemctl reload sshd
[root@servera ~]# systemctl status sshd
● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-05-19 04:21:40 EDT; 52s ago
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 1201 ExecReload=/bin/kill -HUP $MAINPID (code=exited, status=0/SUCCESS)
   Main PID: 1193 (sshd)
      Tasks: 1 (limit: 10799)
     Memory: 1.7M
...output omitted...

Verifique que el servicio chronyd se esté ejecutando. Presione q para salir del comando.

[root@servera ~]# systemctl status chronyd
● chronyd.service - NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-05-19 04:04:44 EDT; 19min ago
  ...output omitted...

Detenga el servicio chronyd y visualice el estado. Presione q para salir del comando.

[root@servera ~]# systemctl stop chronyd
[root@servera ~]# systemctl status chronyd
○ chronyd.service - NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; vendor preset: enabled)
     Active: inactive (dead) since Thu 2022-05-19 04:24:59 EDT; 4s ago
...output omitted...
May 19 04:24:59 servera.lab.example.com systemd[1]: Stopping NTP client/server...
May 19 04:24:59 servera.lab.example.com systemd[1]: chronyd.service: Deactivated successfully.
May 19 04:24:59 servera.lab.example.com systemd[1]: Stopped NTP client/server.

Determine si el servicio chronyd está habilitado para que se inicie en el arranque del sistema.

[root@servera ~]# systemctl is-enabled chronyd
enabled

Reinicie la máquina servera y, a continuación, visualice el estado del servicio chronyd.

[root@servera ~]# systemctl reboot
Connection to servera closed by remote host.
Connection to servera closed.
[student@workstation ~]$

Inicie sesión con el usuario student en la máquina servera y cambie al usuario root. Visualice el estado del servicio chronyd. Presione q para salir del comando.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ sudo -i
[sudo] password for student: student
[root@servera ~]# systemctl status chronyd
● chronyd.service - NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chronyd.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-05-19 04:27:12 EDT; 40s ago
   ...output omitted...

Inhabilite el servicio chronyd para que no se inicie en el arranque del sistema y, luego, visualice el estado del servicio. Presione q para salir del comando.

[root@servera ~]# systemctl disable chronyd
Removed /etc/systemd/system/multi-user.target.wants/chronyd.service.
[root@servera ~]# systemctl status chronyd
● chronyd.service - NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chronyd.service; disabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-05-19 04:27:12 EDT; 2min 48s ago
   ...output omitted...

Reinicie servera y, a continuación, visualice el estado del servicio chronyd.

[root@servera ~]# systemctl reboot
Connection to servera closed by remote host.
Connection to servera closed.
[student@workstation ~]$

Inicie sesión con el usuario student en servera y visualice el estado del servicio chronyd. Presione q para salir del comando.

[student@workstation ~]$ ssh student@servera
...output omitted...
[student@servera ~]$ systemctl status chronyd
○ chronyd.service - NTP client/server
     Loaded: loaded (/usr/lib/systemd/system/chronyd.service; disabled; vendor preset: enabled)
     Active: inactive (dead)
       Docs: man:chronyd(8)
             man:chrony.conf(5)
             
Regrese al sistema workstation con el usuario student.

[student@servera ~]$ exit
logout
Connection to servera closed.
[student@workstation ~]$
Finalizar

En la máquina workstation, cambie al directorio de inicio de usuario student y use el comando lab para completar este ejercicio. Este paso es importante para garantizar que los recursos de ejercicios anteriores no afecten los siguientes.

[student@workstation ~]$ lab finish services-control
