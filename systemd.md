# systemd


### init
init (PID1) ist der erste Prozess, der vom Kernel gestartet wird  

Sytemd ist nach sysVinit und upstart das derzeit aktuelle Initialisierung-    
programm für den Linux-Systemstart. Im Gegensatz zu sysVinit ist es ein  
monolitisches Programm, das viele kleinere Instanzen beinhaltet, wie  
- Programme, Services und Bibliotheken (libraries)
  - systemctl
  - journalctl
  - Init
  - Process Management
  - Network Management (networkd)
  - Login Management (logind)
  - Logs (journald)
  - usw.

### units
Sind von systemd benutzte Einheiten (entities) die bestimmte Aufgaben erfüllen,  
in etwa wie frühere Dienste (Services). Eine Einheit kann z.B. sein:
- Service (Dienste-Konfiguration)
- Socket  (Schnittstellen-Konfiguration)
- Device
- Moutpoint oder Automount point
- Swap file
- Partition
- Startup **target** (ähnlich Runlevels)
- Watched filesystem paths
- Gruppe von extern erzeugten Prozessen

Units sind an unterschiedlichen Stellen zu finden:
- `/lib/systemd/system` - standard systemd Unit files (Distrib.spezifisch)
- `/usr/lib/systemd/system` - lokal Installierte Pakete (via apt-get)
- `/run/systemd/system` - vorläufige Unit files
- `/etc/systemd/system` - Ort für benutzerdefinierte Unit files
  - hier angelegte Konfigurationen überschreiben vorhandene aufgrund der  
    höheren Priorität von `/etc/` in der Filesystem Hierarchy (FSH)
- `/lib/systemd/user` - User-Units, werden bei der An,-Abmeldung gestartet, gestoppt
- `/etc/systemd/user` - vorinstallierte User-Units
- 
Boot-Targets
-

![boot_targets](https://user-images.githubusercontent.com/62411607/209526590-adb25cc3-cd09-4468-8046-5dc0dfe2f003.png)  

- `systemctl isolate graphical.target` wechselt den 'runlevel'
- `systemctl get-default` zeigt den default-level an
- `systemctl set-default TARGET.target` ändert den default-level
- `/etc/inittab` beinhaltet eine Beschreibung zu den default-settings

### journaling commands
Im journal werden alle Kernel logs und die aller Dienste zwingend gespeichert  
(Seit Intstallation des Systems!).

```
~$ journalctl                  zeigt alles seit Installation
              -b                           seit letztem boot
              -b -n                        seit n-letztem boot
              -n 10                  die letzten 10 Einträge (wie tail)
              -f                     letzte 10 und laufende updates
              -u apache              alle Einträge für eine Unit (apache)
              -e               vom Ende aus hochscrollbar
              -r               reverse mode
              -k               nur Kernel 
              -p err           nach Prioritäten Filtern 
                 warning 
                 notice 
              --since today
              --since 2022-03-04
			  
