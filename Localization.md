Lokalisierung, Internationalisierung
--

Lokalisierung (l10n) gestaltet das Programm nach den Lokalen Parametern wie  
- Sprache, Schriftzeichen  
- Währung
- Uhrzeit
- Datum und Datumsformat 
- Wochenanfang, Neujahr usw.
  
Internationalisierung (i18n) meint dagegen nur, den Code so zu programmieren,  
dass später eine Anpassung an die Lokalen Gegebenheiten möglich ist.

Locales und LC_ALL
--

Locales sind Dateien, die für die Übersetzung z.B. des Zeit-und Datumsformats  
zuständig sind. Temporär in der Konsole können bestimmte, vorinstallierte  
Locales vorangestellt werden um die Ausgabe des Datums zu ändern:
```
$ LC_ALL="en_US.utf-8" date
Thu 24 Mar 2022 05:20:58 PM CET
```
```
$ locales -a         hiermit werden alle installierten Locales
C                    angezeigt
C.UTF-8
de_DE.utf8
en_AG
en_AG.utf8
.
.
.
en_US.utf8
en_ZA.utf8
en_ZM
en_ZM.utf8
en_ZW.utf8
POSIX
```
Im verzeichnis `/usr/share/i18n/SUPPORTED` finden sich **unter Ubuntu** die  
aktivierbaren Locales.
Man aktiviert sie mit dem Befehl
```
$ sudo locale-gen "ru_UA.UTF-8"    (Beispielsweise)
$ sudo update-locale
$ LC_ALL="ru_UA.UTF-8" date +"%B" --date="@1"

января                             Ausgabe des Monatsnamens vom 
                                   1.1.1970 um 00:00:01 auf Ukrainisch
```
Dieser Konsolenbefehl setzt die Variable LC_ALL nur für die temporäre Ausführung  
des Programms **date** und ist danach wieder unwirksam im System.

LC_ALL beinhaltet alle LC-Variablen und überschreibt diese, wenn sie für  
bestimmte Aufgaben individuell gesetzt waren.
```
$ env | grep LC                Alle LC_ Untervariablen aus LC_ALL,
LC_ADDRESS=de_DE.UTF-8         die Systemweit gesetzt sind
LC_NAME=de_DE.UTF-8
LC_MONETARY=de_DE.UTF-8        Ubuntu setzt sie automatisch, während 
LC_PAPER=de_DE.UTF-8           CentOS entsprechend konfiguriert werden muss!
LC_IDENTIFICATION=de_DE.UTF-8
LC_TELEPHONE=de_DE.UTF-8
LC_MEASUREMENT=de_DE.UTF-8
LC_TIME=de_DE.UTF-8
LC_NUMERIC=de_DE.UTF-8
```
Auch bei der Zahlenformatierung mit **printf** kommen die Locale zum Einsatz
```
$ printf "%'.2f" 100000 
100.000,00                                    (deutsche Formatierung)
$ export LC_NUMERIC="en_US.UTF-8"             Systemvariable setzen
$ printf "%'.2f" 100000
$ 100,000.00                                  (US-Formatierung)
```
In der Datei `/etc/locale.gen` ist es auch möglich einzelne Locales  
einkommentieren und anschließend mit `sudo locale-gen` aktivieren.  
Dies ist aber aufwändig, da dabei alle Locales neu generiert werden.  

Alle Parameter der einzelnen LC_ Variablen lassen sich folgendermaßen  
einsehen:  
```
$ [LC_TIME="de_DE.UTF-8"] locale -ck LC_TIME
LC_TIME
abday="So;Mo;Di;Mi;Do;Fr;Sa"
day="Sonntag;Montag;Dienstag;Mittwoch;Donnerstag;Freitag;Samstag"
abmon="Jan;Feb;Mär;Apr;Mai;Jun;Jul;Aug;Sep;Okt;Nov;Dez"
mon="Januar;Februar;März;April;Mai;Juni;Juli;August;September;Oktober;November;Dezember"
am_pm=";"
d_t_fmt="%a %d %b %Y %T %Z"
d_fmt="%d.%m.%Y"
t_fmt="%T"
...
```

Standart festlegen
--

Die Variablen können an unterschiedlichen Orten definiert sein.
- **/etc/environment**
- **/etc/locale**
  - **/etc/default/locale** bei Debian/Ubuntu

Diese Textdateien können im Editor bearbeitet werden oder aber auch wie schon  
gesehen geändert werden mit dem Befehl  
```
$ sudo update-locale LC_VARIABLE="neuer Wert"
```
Um neue Einstellungen dauerhaft wirksam zu machen, kann man auch einen  
export Befehl (s.o.) in der .bashrc platzieren.


### CenOS

Mit dem Befehl `localectl set-locale` können die Einstellungen für die  
unterschiedlichen Variablen vorgenommen werden.  
```
# localectl status
   System Locale: LANG=de_DE.UTF-8
       VC Keymap: de-nodeadkeys
      X11 Layout: de
     X11 Variant: nodeadkeys
	 
# localectl set-locale LANG=de_DE.utf8 LC_NUMERIC=en_US.utf8 LC_TIME=ru_UA.utf8
# localectl status
   System Locale: LANG=de_DE.utf8
                  LC_NUMERIC=en_US.utf8
                  LC_TIME=ru_UA.utf8
       VC Keymap: de-nodeadkeys
      X11 Layout: de
     X11 Variant: nodeadkeys
```
Die Änderungen werden in `/etc/locale.conf` eingetragen.  
In der Regel reicht es aber aus, wenn die LANG Variable gesetzt ist.  
Für jeden User kann in seinem home Verzeichnis eine `.i18n` Datei  
angelegt werden, wo die jeweiligen Einstellungen von `/etc/profile.d/lang.sh`  
gefunden werden.  

LANG und LANGUAGE
--
Bei Ubuntu gilt folgende Priorisierung bei der Übersetzung:
```
                               Alle Sprachvariablen
$ locale
LANG=en_US.UTF-8                    P 4    
LANGUAGE=de:en_US               P 1
LC_CTYPE="en_US.UTF-8"              P 3
LC_NUMERIC=de_DE.UTF-8               .
LC_TIME=de_DE.UTF-8                  .
LC_COLLATE="en_US.UTF-8"             .
LC_MONETARY=de_DE.UTF-8              .
LC_MESSAGES="en_US.UTF-8"           P 3
LC_PAPER=de_DE.UTF-8                 .
LC_NAME=de_DE.UTF-8                  .
LC_ADDRESS=de_DE.UTF-8               .
LC_TELEPHONE=de_DE.UTF-8             .
LC_MEASUREMENT=de_DE.UTF-8           .
LC_IDENTIFICATION=de_DE.UTF-8       P 3
LC_ALL=                         P 2
```
Benötigte Sprachpakete können nachinstalliert werden:
```
$ sudo apt-install language-pack-de     oder CentOS
$ sudo yum langinstall de_DE
```
**Zeit in CentOS**  


`# timedatectl -h`  
Zeigt alle wichtigen Befehle.

`# tzselect`  
hilft bei der Suche nach einer bestimmten Zeitzone.  

`# timedatectl set-timezone Asia/Samarkant`  
ändert die Zeitzone nach Usbekistan (west).  

`# ls /usr/share/zoneinfo`  
ist das Verzeichnis für Zeitzonenrelevante Dateien.  
Der Symlink auf die eingestellte Zeitzone liegt in  
```
ls -al /etc/localtime
...   /etc/localtime -> ../usr/share/zoneinfo/Europe/Berlin

alternativbefehl zum anzeigen eines Symlinks  

# readlink /etc/localtime
../usr/share/zoneinfo/Europe/Berlin
```
**... und Ubuntu**  

Die Pfade für die Dateien und Symlinks sind identisch zu CentOS.  
Hier ist aber zur Änderung der Aufruf eines komfortableren Rekonfigurations-  
programms möglich  
`$ sudo dpkg-reconfigure tzdata`

Temporär kann die Variable TZ gesetzt werden:  
`$ export TZ="Asia/Samarkant"`  


