chown (change owner) 
--
```
chown owner:group file/dir    setzt Besitzer und Gruppe einer Datei oder Verzeichnisses
chown owner                   setzt nur den Besitzer
chown :group                  setzt nur die Gruppe
chgrp group                   setzt nur die Gruppe
```
chmod (change modus)
-
```
Rechte:
	    r - read, lesen
	    w - write, schreiben und ändern
	    x - execute, ausführen

bezogen auf:
	    u - User, Eigentümer,
	    g - Gruppe,
	    o - others, Welt
	    a - all, gleiche Rechte für u, g und o

Modifikationen:
	    = Rechte genauso setzen
	    + Recht(e) gewähren
	    - Recht(e) entziehen
```
**Beispiele:**
```
chmod u=rwx,g+w,o-rx file/dir  User,Gruppe,Others gleichzeitig
chmod g-w file/dir             Gruppe Schreibrechte entziehen
chmod o+r                      Gruppe Others Leserecht gewähren
chmod o=                       Gruppe Others alle Rechte entziehen
chmod a=rwx                    allen alle Rechte gewähren
```
oder in **Oktalschreibweise**:
```
Jedes Rechte-Set (rwx) wird durch einen binären Code mit drei Bit gesetzt.

Bit 1 hat den Wert 1 und steht für x
Bit 2 hat den Wert 2 und steht für w
Bit 3 hat den Wert 4 und steht für r

also alle Rechte = binär 111 ergibt den wert 7
keine Rechte     = binär 000                 0
Leserecht        = binär 100                 4 usw.
```
umask
--
> umask                zeigt den Standartwert an (0022)


Der default bei der Erstellung von Dateien und Verzeichnissen ist in
**/etc/login.defs** unter umask  auf 0022 gesetzt.(Früher in /etc/profile).  
Auch diese Zahl ist oktal, wobei die erste 0 obsolet ist.  
Allerdings werden die weiteren Ziffern vom Wert 777 für Verzeichnisse  
und 666 für Dateien subtrahiert, sodass sich als Ergebnis der Modus 
```
755 - drwxr-xr-x für Verzeichnisse und
644 - -rw-r--r-- für Dateien ergibt.
```
Er kann in besonderen Fällen in **.profile** durch Auskommentieren angepasst 
werden.

Sonderrechte SUID-, SGID-, Sticky-Bit
-
```
SUID-Bit (Set UID)    steht als s anstelle von x in den Besitzerrechten
                      und wird als zusätzliche Stelle (4) vor der Oktalzahl
setzten mit           als z.B. 4755 gesetzt. Es sorgt bspweise beim
chmod 4755 oder       Programm passwd dafür, dass ein user sein Passwort 
chmod u+s             eigenständig ändern kann, obwohl das dafür notwen-
                      dige Schreiben in die root-Datei shadow root-Rechte
                      erfordert.
                      Es kann nur auf auführbare Dateien angewendet werden
                      und funktioniert nicht mit Skripten, die zur Aus-
                      führung einen Interpreter benötigen, dem seinerseits
                      Sonderrechte fehlen (.sh oder .py).C funktioniert,
                      weil kompiliert.

SGID-Bit (Set GID)    Bei einer Datei mit Ausführungsrechten läuft diese
                      immer im Kontext der Gruppe.
setzen mit            Bei einem Verzeichnis vererbt sich die dafür gesetzte
chmod 2755 oder	      Gruppe auf alle darin enthaltenen Dateien und Unter-
chmod g+rxs           verzeichnisse.

Sticky-Bit            Wenn es bei einem Ordner gesetzt ist, können darin
                      erstellte Dateien oder Verzeichnisse nur vom Besitzer
                      selbst bearbeitet oder gelöscht werden.
                      Wird nur oktal als zusätzliche vorangestellte 
                      Ziffer 1 gesetzt.

```
