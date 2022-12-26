Systemzeit verwalten
-

- **UTC** Universal Time Coordinated (Koordinierte Weltzeit)
  - ehemalige **GMT** (Greenwich Mean Time)
  - **Null Meridian** als Ausgangspunkt zur Berechnung anderer Zeitzonen
- Format **UTC** +n bzw -n bezieht sich auf die Entfernung des Längengrades  
  der zu ermittelnden Zeitzone zum Null Meridian
- **+n** Zeitzonen östlich vom NM
- **-n** westlich vom NM
- **CEST** Central European Summer Time wird entsprechend Addiert  
  in Deutschland im Sommer **UTC +2 CEST** im Winter **UTC +1**
- **EDT** Eastern Daylight Time in New York **UTC -4**  
  

> Ein Zeitstempel wird anhand der Systemzeit bei der Anmeldung gesetzt.  
> In Widows Systemen ist dafür Cerberos verantwortlich.  

Wichtig z.B. für
- **Zertifikate** die nach ablauf des Zeitstempels ihre Gültigkeit verlieren
-	**Authentifizierung** zwischen Domain und Client

### date, hwclock

Zeitausgebe in Linux Systemen kann aus verschiedenen Quellen stammen.  
- **sudo hwclock** Hardware Uhr vom Mainboard (zur Laufzeit autark)  
  **/etc/adjtime** Datei mit Info zum Zeitformat (Ubuntu 20.04 nicht mehr vorh.)  
- **date** und **hwclock** können geringfügig voneinander abweichen

Setzt man mit **date** eine andere Zeit, bleibt die **hwclock** davon unberührt:  
```
$ sudo date 031020152007
$ Sa 10. Mär 20:15:00 CET 2007
$ sudo hwclock
$ Mi 30. Mär 10:45:34 CEST 2022
```
mit  
`$ sudo hwclock --set --date="2011-08-14 16:45:05"`  
lässt sich auch die **hwclock** ändern.  

Im Gegensatz zu CentOS ist die mit **date** gesetzte Zeit unter Ubuntu  
allerdings nicht persistent.  

**hwclock und date synchronisieren**
```
$ sudo hwclock -w               passt Hardwarezeit der Softwarezeit an
$ sudo hwclock -s               passt Systemzeit der Hardwarezeit an
```
NTP (Network Time Protocol)
-

> NTP ist ein Zeitservice, mit dem sich die Systemzeit mit dem Internet  
> synchronisieren lässt. Dies ist ein sog. **Fire & Forget** Dienst.  
> D.h. einmal gestartet muss man sich nicht mehr darum kümmern  

- offener Standart, von unterschiedlichen Systemen und Plattformen genutzt
- ermöglicht deren Synchronisation im Internet auch bei variablen Laufzeiten  
  - die Zeit zwischen Senden und Empfang eines Zeitwertes kann sehr genau  
	herausgerechnet werden. Dadurch minimale Abweichungen.

![internetzeit](https://user-images.githubusercontent.com/62411607/209526407-51c16011-eb36-4b5c-a404-a12a3292408d.png)


