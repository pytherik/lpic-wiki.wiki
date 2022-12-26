sysVinit
-
(sprich sys-five-init)

War jahrelang Standardsystem für den Bootprozess von Linux.  
Obwohl systemd der aktuelle Standard ist, hat sysVinit noch eine große   
Bedeutung bei der Verwaltung von Serverdiensten.

- **init** (PID1) wird vom Kernel gestartet
- **init** 'forked' weitere Prozesse nacheinander (nicht parallel, wie systemd!)
- **/etc/init.d** beinhaltet Shellskripte. Sie starten oder stoppen
  - Subsysteme
  - Komponenten
  - Serverdienste
- **/etc/rc[0-6|S]** enthält Verlinkungen (Symlinks) auf **Initskripte**
  - S\<Ziffer>\<Skriptname> - startet Skript
  - K\<Ziffer>\<Skriptname> - stoppt Skript
- **Runlevel [0-6]** sind die verschiedenen Bootlevel rc[0-6]
  
![runlevel](https://user-images.githubusercontent.com/62411607/209525746-aec076fb-132b-4045-b44f-7d6503b882fa.png)
  
Befehle:
- `ps ax` - alle Prozesse anzeigen
- `pstree` - als Verzeichnisbaum anzeigen
- `runlevel` - aktueller Runlevel (0-6)
  - **N 5** - bedeutet der Runlevel ist 5 und hat keinen Vorgänger
  - **3 5** - heißt, dass von Runlevel 3 zu 5 gewechselt wurde
- `intit [0-6]` - Runlevel wechseln
- `service \<Dienstname> start|stop|status|restart|reload` - Kontrollbefehle

   
