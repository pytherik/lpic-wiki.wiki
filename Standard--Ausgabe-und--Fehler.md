Standartausgabe (Stdout)
-

> für die Weiterleitung der Standartausgabe ist das Symbol  
> **1>** bzw. **1>>** verantwortlich.  
> Die **1** wird üblicherweise weggelassen.  

```
$ echo "Hallo Honks!" > honks.txt              erzeugt bzw ersetzt 'honks.txt'
$ echo "Ich grüße Euch!" >> honks.txt          fügt eine Zeile hinzu
```
Das gleiche funktioniert auch mit cat:
```
$ cat > honks.txt                              Eingabe mehrerer Zeilen möglich
Hallo Honks!
Ich grüße Euch!
$ cat >> honks.txt                             Hinzufügen mehrerer Zeilen auch
alle!
Zuammen!
$ cat honks.txt
Hallo Honks!
Ich grüße Euch!
alle!
Zuammen!
```  
Inhalte von Dateien können so in neue Dateien eingebracht werden.
```
$ cat alter_Text.txt > neuer_Text.txt          erstellt, ersetzt
$ cat anderer_Text.txt >> neuer_Text.txt       fügt hinzu
```
Nicht nur die Ausgabe von `echo` und `cat`, sondern alle Ausgaben von  
Ausgaben erzeugenden Programmen können so weitergeleitet werden.  
`ls`, `sed`, `cut`, `awk` usw.


### Standartfehler (Stderr)
 > Um eine Fehlerausgabe weiterzuleiten wird das Symbol  
 > **2>** bzw **2>>** verwendet, wobeit die **2** hier nicht  
 > weggelassen werden darf.  
 
 ```
 $ cat falsch.txt 1> kein_fehler.txt 2> fehler.txt      Kombination aus beiden
 ```
 Stdout sowie Stderr in eine gemeinsame Datei weiterleiten:  
 ```
 $ (ls && error) > mit_fehler.txt 2>&1         leitet Stderr zu Stdout und somit  
                                               beides nach 'mit_fehler.txt'    
```  
Die Reihenfolge der Weiterleitungen darf nicht umgedreht werden.  
Folgende Schreibweise ist kürzer und erscheint logischer:  
```
$ (ls && error) &> mit_fehler.txt  
```
Umgekehrt kann **stdout** auch nach **stderr** umgeleitet werden:  
```
$ echo "kein Fehler" >&2
```
**Extit-Code $?**

> Die Variable **$?** beinhaltet den Exit-Code, welcher bei normaler Beendigung  
> eines Programms **0** und bei Fehlerhafter Beendigung **1** ist.  

Es kann eine Hilfe bei der Prüfung des Erfolges eines Befehls sein.

