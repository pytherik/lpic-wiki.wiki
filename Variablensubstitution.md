Variablensubstitution
-

**Beispiel**  
```
$ var1="Wert"      weist einen  String zu 
$ var2=5                 eine     Zahl zu
$ var3=var2              eine Variable zu
$ var4=var2 + var3       rechnen mit Leerzeichen ist erlaubt
$ echo "$var1 los"
Wert los
$ echo "$var1los"        sucht die Variable var1los und findet sie nicht

$ echo "${var1}los"      hier sind die Werte abgegrenzt und erscheinen nahtlos 
Wertlos
```
Um zu vermeiden, dass Variableninhalte von der Kommandozeile bei der Ausgabe  
als Befehle erkannt werden müssen sie von Anführungszeichen eingerahmt sein.  

Befehlssubstitution
-

```
$ jetzt=`date +"%H:%M:%s"`     Beide Schreibweisen sind möglich
$ heute=$(date +"%d.%m.%Y")    (Geschmackssache)


