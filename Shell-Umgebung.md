Shell-Umgebung
--

**non-login shell**
```
/.bashrc           aber auch   
/etc/bash.bashrc  
```

werden beim Start ausgeführt

**login shell**
```
/etc/profile       ruft auf
/etc/bash.bashrc
```


wenn also für **non-login shell** sowie **login shell** die gleicht Konfiguration  
gewünscht ist, reicht es aus, die `/etc/bash.bashrc` anzupassen.

Variablen
--
es gibt
- lokale und
- Umgebungsvariablen

```
$ NAME="Blödi"          lokale Variable
$ export NAME="Blödi"   Umgebungsvariable
```

Lokale Variablen sind nur in der aktiven Shell abrufbar, während Umgebungs-  
variablen auch noch in einer neuen Shell erreichbar sind.
Um sie auszulesen muß ein $ Zeichen vorangestellt werden.  
```
$ echo $NAME

$ unset NAME           löscht die Variable
```


### $PS1

ist die Variable in der das Prompting definiert wird. Es kann verschiedenfarbig  
ausgelegt werden und viele Parameter enthalten. Diese findet man unter  

`$ man bash`  

wennn man dort mit / nach prompting sucht.

**Farben**

Unter Ubuntu kann mit 
```
$ sudo apt-get install colortest
$ colortest-16b
```
ein Hilfsprogramm installiert werden womit man die Farbcodierung für die  
entsprechenden Farben angezeigt bekommt

`$ dircolors -p`  

listet alle existierenden Farbzuweisungen auf. Mit einer selbstangelegten   
`.dircolors` Datei im Home Verzeichnis kann man Manipulationen vornehmen.

```
$ dircolors -p > ~/.dircolors    erstellt die Datei aus vorhandenen 
                                 Farbzuweisungen und kann nun geändert werden
```

**inputrc**

```
$ /etc/inputrc         definiert die Tastenkombinationen für die Kommandozeile
```

Um eigene Tastenkombinationen hinzuzufügen oder bestehende abzuändern  
legt man wiederum im home Verzeichnis eine extra .inputrc an.
```
$ touch .inputrc      diese sollte die Zeile

                      $include /etc/inputrc
					  
                      enthalten, wenn die dort abgelegten Tastaturbefehle
                      erhalten bleiben sollen.
$ bind -f .inputrc    oder
$ bash                machen die Änderungen wirksam
```


