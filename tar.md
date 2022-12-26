tar (engl. Teer, für 'tape archiver') 
-

- **tarball** - Archivdatei mit der Endung .tar
  - Diese kann mit gzip oder bzip2 komprimiert werden.
 ```
tar -cf ziel.tar file1 file2...        create file archive (erstellen)  
                                        relative Pfade werden einbezogen  
tar -czf ziel.tar.gz  file1 file2...   erstellen und gzip komprimieren
tar -cjf ziel.tar.bz2 file1 file2..    erstellen und bzip2 komprimieren
```
```
tar -xf archiv.tar              .tar entpacken  
tar -tf archiv.tar              .tar Inhalt anzeigen  
tar -xzf archiv.tar.gz          gzip  Archiv entpacken  
tar -xjf archiv.tar.bz2         bzip2 Archiv entpacken  
```

> **gzip file.tar  —> file.tar.gz**  
> **bzip2 file.tar —> file.tar.bz2**  


- gzip  [-1 ... -9] file.tar  oder  
- bzip2 [-1 ... -9] file.tar  packt eine Datei mit 
   - -1 : niedrigster Komp.Stufe
   - -9 : höchster Komp.Stufe
   - **per default auf -9 gesetzt.**


Dateien entpacken:
-
```
gunzip  file.tar.gz    oder
gzip -d file.tar.gz

bunzip2  file.tar.bz2   oder
bzip2 -d file.tar.bz2   machen dasselbe!
```
> !Die so entpackten Dateien sind immer noch Archive, 
  nur nicht mehr komprimiert also file.tar !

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
