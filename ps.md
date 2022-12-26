ps
-

```
ps ax
ps aux
ps ef
ps -p PID
ps -ef
ps -eF
pstree
```
obige Befehle zeigen unterschiedlich ausführlich die laufenden Prozesse an,  
wobei `ps aux` der ausführlichste ist. `pstree` zeigt Baumansicht.  
`ps -p PID` bestimmten Prozess anzeigen.
- BSD Notation - Optionen ohne Bindestrich
- Linux Notation           mit Bindestrich
- GNU Notation  mit doppeltem Bindestrich und ausgeschrieben


top
-

zeigt eine Übersicht über laufende Prozesse, die sich ständig aktualisiert.  
Sie sind nach der höhe der CPU Auslastung sortiert.  
- **Shift M** sortiert nach Arbeitsspeicherauslastung
- **Shift P** zurück zur CPU-Sortierung
- **h** ruft die Hilfeseite auf(**Esc** oder **q** zum verlassen der Hilfe)
- **q** zum Beenden


htop
-

> ist nicht bei allen Distributionen vorinstallier, kann aber mit  
> apt-get install htop nachinstalliert werden

ist farbig und dadurch übersichtlicher.
- **,** (Kommataste) zeigt eine Spalte zur Auswahl der Sortierung
- **F4** zur Eigabe eines Suchfilters (nochmalig **F4** und **Esc** zum beenden)
- **F5** Baumansicht mit Prozesshierarchie (toggle)
- **F1** Hilfe (toggle)
- **q** zum Beenden

Hintergrundprozesse
-

```
./programm &
[1] 19373             [bg Prozess Nr] PID
```  

Durch dass Kaufmannsund wird dieses Programm im Hintergrund ausgeführt,  
d.h. die Konsole ist weiterhin bedienbar.

```
$ jobs
[1]   Running                 ./programm1.sh &
[2]-  Running                 ./programm2.sh & (- für den vorhergehenden Proz.)
[3]+  Running                 ./programm3.sh & (+ für den neuesten Proz.)
```

`$ jobs -l` gibt zusätzlich die PID der Prozesse aus  

`$ %[n]` oder    
`$ fg [n]` holt den nten Prozess in den Vordergrund. **^Z** stoppen (Suspend)    
`$ bg [n]` lässt ihn dann im Hintergrund weiterlaufen.  

Arbeitet man mit mehreren Shells, werden mit `ps` nur die Prozesse der   
in der aktuellen Shell gestarteten Programme gelistet. Um die Prozesse  
anderer Shells zu kontrollieren wird `ps ax` verwendet.  
Um ein versehentliches Beenden eines Programms durch das Schließen einer  
Shell zu vermeiden, benutzt man den Befehl  
`$ nohup ./programm`  
nohup legt eine Datei `nohup.out` an, wo eventuelle Ausgaben des Programms  
abgelegt werden, da diese in der Shell nicht zu sehen sind.  

> mit `nohup`gestartete Programme können nicht in den Vordergrund geholt  
> werden und müssen deswegen mit `kill [PID]` beendet werden, soweit  
> keine andere Möglichkeit vom Programm dazu zur Verfügung steht.

Nachträglich können laufende Prozesse von der Shell mit dem Befehl  
`$ disown %[n]` entkoppelt werden.  

kill - Prozesse beenden
-

```
$ kill -l
 1) SIGHUP       2) SIGINT       3) SIGQUIT      4) SIGILL       5) SIGTRAP
 6) SIGABRT      7) SIGBUS       8) SIGFPE       9) SIGKILL     10) SIGUSR1
11) SIGSEGV     12) SIGUSR2     13) SIGPIPE     14) SIGALRM     15) SIGTERM
16) SIGSTKFLT   17) SIGCHLD     18) SIGCONT     19) SIGSTOP     20) SIGTSTP
21) SIGTTIN     22) SIGTTOU     23) SIGURG      24) SIGXCPU     25) SIGXFSZ
26) SIGVTALRM   27) SIGPROF     28) SIGWINCH    29) SIGIO       30) SIGPWR
31) SIGSYS      34) SIGRTMIN    35) SIGRTMIN+1  36) SIGRTMIN+2  37) SIGRTMIN+3
38) SIGRTMIN+4  39) SIGRTMIN+5  40) SIGRTMIN+6  41) SIGRTMIN+7  42) SIGRTMIN+8
43) SIGRTMIN+9  44) SIGRTMIN+10 45) SIGRTMIN+11 46) SIGRTMIN+12 47) SIGRTMIN+13
48) SIGRTMIN+14 49) SIGRTMIN+15 50) SIGRTMAX-14 51) SIGRTMAX-13 52) SIGRTMAX-12
53) SIGRTMAX-11 54) SIGRTMAX-10 55) SIGRTMAX-9  56) SIGRTMAX-8  57) SIGRTMAX-7
58) SIGRTMAX-6  59) SIGRTMAX-5  60) SIGRTMAX-4  61) SIGRTMAX-3  62) SIGRTMAX-2
63) SIGRTMAX-1  64) SIGRTMAX
```


**SIGTERM** (15) ist das Basissignal das von **kill** verwendet wird.  
Es gibt dem Programm die Möglichkeit, sich regulär zu beenden   
und temporäre Dateien zu löschen.  


**SIGKILL** (9) wird verwendet, wenn das zu beendende Programm nicht mehr  
reagiert. Es wird dann hart 'gekillt'. Das Problem dabei ist, dass  
offene Verbindungen und Dateien nicht mitbeendet werden, und dadurch  
'Karteileichen' im System verbleiben können.  

**SIGINT** (2) für interrupt, entspricht der Tastenkombination **^C** und beendet  
Programme ähnlich wie **SIGTERM**.  

**SIGSTOP**(19) führt wie **^Z** zum Anhalten des Prozesses.  

**SIGHUP** (1) wird an Programme gesendet, die beim Schließen einer Shell noch  
laufen.  

**SIGTERM**, **SIGINT** und **SIGHUP** sind weitestgehend gleiche Signale in  
unterschiedlichen Situationen.  

Mehrere Programme gleichzeitig zu schließen funktioniert mit dem Befehl  
`$ killall programmname*` oder auch  
`$ killall prog1 prog2 usw`  

nice-level
--

> müssen nur selten justiert werden, um die Performance  
> bestimmter Programme zu optimieren  

gibt an, wie hoch die Priorität bei der Bearbeitung des Prozesses  
durch die CPU ist.  
Er liegt standartmäßig bei 0, kann aber Werte zwischen -20 und +19 annehmen,  
wobei dieser Wert als Nettigkeits-Level zu verstehen ist, also:   
```
+19      sehr nett => geringste Priorität!  
-20 gar nicht nett => höchste Priorität!  
```
Der `nice`- Befehl wird auf Programme angewendet die nocht nicht gestartet  
wurden.  
Ein herabsetzten des **nice-levels** ist nur mit root-Rechten möglich.  
Die Priorität absenken darf auch der normale User.  

```
$ nice -10             setzt nice-level auf +10
# nice --16                             auf -16
```

Mit `renice` lässt sich die Priorität eines schon laufenden Programms ändern.  
Auch hier darf der normale User die Priorität nur verringern.
```
$ renice  x -p [PID]    nice-level von Prozess [PID] auf x festlegen
# renice -x -p [PID]                               bzw. -x
```

