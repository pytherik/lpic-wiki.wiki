shared libraries
--  
Programmbibliotheken, die häufig gebrauchte Funktionen allgemein verwendbar  
machen, d.h. jedes Programm, das diese Funktionalitäten benötigt bedient sich  
dieser an einer Stelle und verschlankt somit seinen Code.  
Dadurch entstehen Abhängigkeiten die zu Problemen führen können:  
wenn eine Bibliothek die von einem Programm benötigt wird nicht vorhanden ist,  
dann funktioniert es nicht (mehr).
![shared_libraries](https://user-images.githubusercontent.com/62411607/209525814-e072ae57-a7dc-47b8-b632-8335a5e8a2ba.png)
es.png)
### Organisation
- **ld.so** prüft bei einem Programmstart dessen Abhängigkeiten, lädt sie  
  in den Arbeitsspeicher und verlinkt sie dann dynamisch mit dem Programm.  
  Heute übernehmen auch andere Tools diese Aufgabe und ld.so enthält dann  
  die Links zu diesen neueren Linkern und  Loadern.
- **ld.so.conf** ist die zentrale Konfigurationsdatei und enthält einen  
  **include** Befehl auf **ld.co.conf.d**
- **ld.so.conf.d** diese enthält weitere Dateien mit Pfaden zu den Bibliotheken:
	- **/lib**
	- **/lib64**
	- **/usr/lib**
	- **usw.**  
	  
Eigene Bibliotheken können durch Angabe von Pfaden in **id.so.conf**,  
**libc.conf** usw. oder durch eine Pfadangabe in **LD_LIBRARY_PATH**  
eingebunden werden.
- **ldconfig** erstellt einen Binärcache in **ld.so.cache**
- **ld.so.cache** enthält alle erkannten Bibliotheken.  
  Auf diesen wird vom System zugegriffen wenn eine Bibliothek benötigt wird.
- **ldd** ist der Befehl um die Abhängigkeiten anzuzeigen

`$ ldconfig -p`   
- durchsucht alle infragekommenden Konfigurationsdateien nach Pfaden:
	- **ld.so\***  
	- **ld.so.conf.d**
	- **/lib**, **/lib32**, **/lib64**, **/libx32**, bzw. deren Verlinkungen
	- **LD_LIBRARY_PATH**
 
und listet alle eingebundenen Bibliotheken mit Pfaden auf.
```
$ ldd /pfad/zum/Programm      zeigt alle Abhängigkeiten eines Programms
                              und signalisiert auch wenn etwas fehlt(not found)
```
> mithilfe der so gewonnenen Informationen lassen sich fehlende  
> Abhängigkeiten erkennen und die benötigten Pakete können nachinstalliert werden  

							

