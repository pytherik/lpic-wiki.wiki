Pipes und Filter
-

> Zum Filtern von Dateiinhalten stehen diverse Filterprogramme zur Verfügung,  
> die durch Pipes miteinander kombiniert werden können.  

**cut**  

- **-d** ist der Delimiter, der per default auf Tabulator gesetzt ist (Ubuntu)
  - ist dies nicht der Fall so gilt die Schreibweise **--delimiter=$'\t'**
- der Delimiter darf nur ein einzelnes Zeichen sein
- **-f** bekommt die Spalte(n) übergeben, die angezeigt werden sollen
  - **-f5** zeigt nur die 5te Spalte
  - **-f1,3,5** Spalten 1, 3 und 5
  - **-f2-4** Spalten 2 bis 4

```
$ cut -d"," -f1-3,5 datei.csv      zeigt Spalten 1-3 und Spalte 5
```  

**wc** (word count)  

- ohne Parameter: lines	  words	  bytes
- **-l** nur Zeilen
- **-w** nur Wörter
- **-c** nur Bytes oder Zeichen

**xargs**

xargs wird verwendet, um die Ergebnisse einer Filterung als einzelne Argumente  
einem weiteren Filter oder zur sonstigen Verwendung zu Verfügung zu stellen:  
```
$ find . -maxdepth 1 -type f | xargs wc  jede Datei wird von wc bearbeitet
   126    535   3995 ./.bashrc
     1      7     53 ./fehler.txt
   181    525   3707 ./.bash_aliases
     3     15     79 ./soso.txt
   ...
$ find . -maxdepth 1 -type f | wc        nur der Count vom Gesamtergebnis
    40     40     578
```   
**nl (numbered lines)**

```
$ nl datei.txt                            numeriert keine Leerzeilen
$ nl -ba                                  numeriert alle Zeilen
```
**od** (Zeichen umformatieren)

`$ od -t x1z datei.txt`  

wandelt einen Text in Hexadezimalzahlen (-t x1) um und gibt in einer rechten  
Spalte die entsprechenden ASCII Codierungen mit aus.  

**tr** (translate)

ersetzt einzelne Zeichen in einem Text:

```
$ echo "Hello Nele" | tr e a
Hallo Nala   
$ echo "hello nele" | tr h H
Hello nele
$ echo "hello nele" | tr hn HN
Hallo Nele
$ echo "Hello Nele" | tr A-Z 1
1allo 1ele 
$ echo "Hello Nele" | tr [:lower:] [:upper:]
HELLO NELE
usw. usf...
```
Weitere Optionen:  
- A-Z alle Großbuchstaben ohne Umlaute
- A-ZÖÜÄ mit Umlauten
- dem entsprechend a-z und a-zöüä
- (-d) [:alpha:] Groß- und Klein ohne Uml. (-d für löschen)
- (-d) [:digit:] alle Zahlen
- (-d) [:blank:] horizontale Leerzeichen
- -s löscht alle sich wiederholenden 
  
> Praktischer Nutzen wäre z.B. aus eine tsv-Datei in eine csv-Datei zu  
> konvertieren.  
>  
> `$ cat nasa.logs.tsv | tr '\t' ';' > nasa.logs.csv  # Semikolon für excel usw.`  
>  
> beachte die einfachen Anführungszeichen, siehe auch --delimiter bei **cut**

**expand**  

> Zur Verbesserung der Lesbarkeit von tsv Dateien oder anderer tabulatorischen  
> Textdateien kann man mit dem expand-Befehl die Tabulatorweite vergrößern.  
> **unexpand** mit den gleichen Parametern setzt die Einstellung zurück.  
```
$ head nasa.log.tsv | expand -t 25       erweitert den TAB auf 25 Leerstellen
```
**fmt, pr**

> Textformatierung zur besseren Lesbarkeit durch Festlegung der Zeilenumbrüche  
> bzw. **pr** zur Formatierung für den Druck.  
```
$ fmt -w 80 datei.txt         setzt den Zeilenumbruch auf 80 statt Standart 75  
```
**paste**

> Hiermit lassen sich mehrere Dateien zusammenführen. Spalten werden durch einen  
> konfigurierbaren Parameter voneinander getrennt (Standart ist TAB).  
```
paste -d '_' file1 file2
```

**split und md5sum, sha256sum**

> Um sehr große Dateien in kleinere Teile zu zerlegen gibt es den Befehl **split**,  
> der diese in 1000 Zeilen Lange Dateien aufteilt. Sie werden beginnend mit  
> xaa, xab, xac usw. benannt, wobei die erste Stelle immer das x bleibt.  
> Diese lassen sich dann einfach mit dem cat Befehl wieder zusammensetzen.  
```
$ cat x* > neue_Datei.tsv               oder auch
$ ls x* | xargs cat > neue_Datei.tsv
```
Um zu prüfen, ob die so entstandene 'neue_Datei.tsv' auch identisch mit der  
Ursprungsdatei ist, erstellt man eine Prüfsumme. Dazu gibt es verschiedene  
Befehle, die sich in ihrer Sicherheit unterscheiden.  
Derzeitiger Standart ist sha256. Dieser wird auch auf iso-Downloads angewendet,  
um Fehler oder Vireninfiltration auszuschließen.  
Älterer Standart ist md5sum.  
```
$ md5sum neue_Datei.tsv Ursprungsdatei.tsv

86b72a5e885d5502d13cc4e792011598  neue_Datei.tsv
86b72a5e885d5502d13cc4e792011598  Ursprungsdatei.tsv

$ sha256sum neue_Datei.tsv Ursprungsdatei.tsv

a5245acdb0300ac1b415b1f46bd2aadf08376cb61af7232f166bbec6e56f3069  neue_Datei.tsv
a5245acdb0300ac1b415b1f46bd2aadf08376cb61af7232f166bbec6e56f3069  Ursprungsdatei.tsv
```  

**bzcat, xzcat, zcat**

> Mit diesen drei Befehlen lassen sich die unterschiedlich komprimierten  
> Formate dekomprimiert auslesen, ohne sie komlett entpacken zu müssen.  

- **bzcat** .bz2 Dateien
- **xzcat** .xz Dateien
- **zcat** .gz Dateien

Wenn die Ausgabe einer großen Datei direkt komprimiert werden soll so kann  
diese durch bzip2 gepipt werden und in eine .bz2 Datei weitergeleitet werden.  
```
$ cat große_Datei.txt | bzip2 > grosse_komprimierte_Datei.txt.bz2
```
 
