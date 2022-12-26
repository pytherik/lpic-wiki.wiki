Zeichenkodierungen
--

- **ASCII**  
  - am 17.6.1963 von der ASA, heute: ANSI (American Standard Assosiation)  
	zum Standart erklärt. 
  - besteht aus 7 bit = 2^7 = 128 Zeichen
  - Großes und kleines Alplhabet, Sonderzeichen
  - ohne Umlaute 
	
- **ISO-8859-1 (LATIN-1)
  - 8 bit = 2^8 = 256 Zeichen
  - alle ASCII Zeichen
  - Westeuropäische Umlaute, Akzente usw.
- **ISO-8859-7**
  - 8 bit
  - ASCII
  - griechische Schrift
- **ISO-8859-X**
  - die neben dem ASCII Zeichensatz übrigen 128 Zeichen können  
	ganz unterschiedlich belegt sein
	
- **UNICODE**
  - hat das Ziel alle Schriftzeichen zu erfassen
  - 17 "Unicode-Ebenen" à 2^16 = 65,536 Zeichen
    - sind in viele Blöcke unterteilt
	- es sind erst 6 Ebenen belegt!
	- ein Block kann z.B. Emoticons enthalten :-)
  - **UTF-32**
    - benötigt 32 bit pro Zeichen (viermal soviel wie ISO-8859 !)
	- viel Speicherbedarf auch für einfache Zeichen
  - **UTF-16**
  - **UTF-8**
    - variable Bitlänge
	  - ! anhand des Speicherbedarfs kann nicht mehr  
	    die Länge eines Textes bestimmt werden!
	- ASCII Zeichen =>  1 Byte,  8 bit
	- Umlaute       =>  2 Byte, 16 bit
	- Emoticons     =>  4 Byte, 32 bit  

In der Konsole lassen sich die **Formatierungen** von Textdateien **konvertieren**:
```
$ cat umlaute.txt
Hall�chen, immer sch�n gem�chlich und gem�tlich!

$ iconv -f ISO-8859-1 -t UTF-8 umlaute.txt
Hallöchen, immer schön gemächlich und gemütlich!

mit
$ iconv -f ISO-8859-1 -t UTF-8 umlaute.txt -o Zieldatei.txt
lässt sich das Ergebnis abspeichern.
```

