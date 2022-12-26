grub, grub2  
---
GRUB - Grand Unified Boot System

- ist der Standard-Bootloader von Linux.
- Aktueller Standard ist GRUB2 (meistens nur GRUB), der alte Standard ist
  GRUB1, auch GRUB legacy.
- wird in den MBR oder den ersten Sektor der Boot-Festplatte geschrieben
  und von BIOS/UEFI aufgerufen

  - Stage 1 (MBR)  verweist auf /boot         bereitet den Systemstart vor
  - Stage 2        übergibt     /boot/grub(2) an den Linux-Kernel zur 
											  weiteren Verarbeitung


	
```
	/boot/grub/grub.conf	ist eine zusammengesetzte Konfigunationsdatei.
				Sie darf nicht geändert werden und holt sich 
				ihrerseits Informationen aus
	/etc/grub.d und  

	/etc/default/grub	manuelle Konfigurationsdatei  
				wird hier etwas geändert, muss mit
	bei Debian/Ubuntu	grub-mkconfig -o /boot/grub/grub.conf, bzw.
  	bei Red Hat		grub2-mkconfig -o /boot/grub2/grub.conf 						  
				die neue grub.conf geschrieben werden.
```
- grub-install /dev/sd*    wird zum reparieren oder umplazieren verwendet 

Partitionierung
--

Partitionen legen die grundsätzlichen Speicherbereiche auf einem Daten-
träger fest. Diese sind erst nach der formatierung mit einem Dateisystem
nutzbar.
Klassische MBR Partitionierung

- MBR hat maximal 4 primäre Partitionen oder 3 primäre und 1 erweiterte
  mit beliebigen logischen Partitionen
```		
 |¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯| 
 | Partition 1    | Partition 2    | Partition 3     | 1.logische   | 2.logische   |
  ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯  
   primär	      primär            primär       |——————————erweitert——————————|
```
GPT Partitionierung
--
- Größe frei wählbar, maximal 128 Partitionen
- Reihenfolge der Numerierung ist theoretisch beliebig
- keine Unterteilung primär und logisch
```sh
|¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯|
| Partition 1  | Partition 2  | Partition 3   |  Part. 5.  |  Part. 6   |
 ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯
 ```
um sie zu nutzten, müssen Partitionen

- mit einem Dateisystem formatiert werden
- im Dateisystem-Baum eingehängt werden (mounten)

1. **Desktop System (Normaler User):**
```
|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯| swap = 
| /  (root) , alles an einer Stelle             | Swap  | Auslagerungssp. 
 ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯
```
2. **Serversystem:**
```
|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯| 
| /boot             | / (root)              | /var              |  Swap | 
 ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯ 
```
3. **Multiusersystem:** 
```
|¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯|¯¯¯¯¯¯| 
| /boot     | / (root)     | /var     | /home                    | Swap |
 ¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯¯  
```
> **Achtung!**  
> Systemstart-relevante Verzeichnisse sollten nicht einzeln gemountet werden:  
> z.B. /etc, /dev, /usr, /bin, /sbin u.a.

fdisk  
--
```
fdisk -l /dev/sd*     Infos zur Partitionierung anzeigen
fdisk /dev/sd*        Partitionierungsprogramm starten
```
gdisk
--
**Alternative zu fdisk**

Dateisysteme
--
Dateisysteme **organisieren** die Ablage der Daten.

**Linux** Dateisysteme sind:

- **ext2** (Second Extended) - alt
                         - maximal 32 TB
						 - UNIX Rechteverwaltung
						 - kein Journaling
- **ext3** baut auf ext2 auf - alle ext2 Features
                         - ebenfalls max. 32 TB
						 - enthält Journaling-Funktion
- **ext4** baut auf ext3 auf - max. 1 EB (Exabyte)
                         - Journaling
						 - Geschwindigkeiteoptimierung

**weitere** Dateisysteme (Auswahl):

- **btrfs** (better FS)      - SUSE Standard
                         - sehr leistungsfähig (z.B. Snapshots)
                         - teilweise fehlerhaft im Betrieb
- **ReiserFS** (Hans Reiser)- sehr effizient mit kleinen Dateien
                         - nur noch selten eingesetzt (akt. Reiser4)
- **XFS**                    - alt, ausgereift, stabil
                         - bes. mit großen Partitionen
						 - selten im Desktop-Bereich
- **ZFS**                    - von Sun-Microsystems entwickelt
                         - seht leistungsfähig
						 - zahlreiche Features
						 - hauptsächlich auf Servern eingesetzt
						 - auf Linux Systemen als Open ZFS einsetzbar

**Microsoft**:

- **Fat16, Fat32** (ohne Rechteverwatung)
- **NTFS**         (Microsoft Standard)
- **exFAT**        (Flash-Speicher)

> **nicht** für den *nativen* Einsatz unter Linux geeignet;  
> das Arbeiten mit
ihnen wird aber mehr oder weniger gut unterstützt.

Formatieren
--
**parted -l**      zeigt den aktuellen Stand

**Swapspace** aktivieren, Partition als **swap** formatieren:
```
mkswap /dev/sd*
```
**Swap-Partition** aktivieren/deaktivieren:
```
swapon /dev/sd* bzw. swapoff /dev/sd* 
```

in **/proc/swaps** sind die derzeit genutzten swaps eingetragen.  
Die Einträge lassen sich mit 
- cat /proc/swaps oder mit  
- **swapon -s**    anzeigen

#### Andere Partitionen
```
mkfs.ext4 /dev/sd*    formatiert als ext4  
mkfs -t ext3 /dev/sd* alternative schreibweise zur . Notation 
mke2fs /dev/sd*       formatiert nur ext2 
```
**mkfs** gefolgt von **2Mal TabTaste** zeigt alle Formatierungsmöglichkeiten an

> um **mkfs.xfs** ausführen zu können muss bei Ubuntu **xfsprogs** nachinstalliert werden.  
> Bei CentOs bereits vorhanden.  
> Um eine bereits existierende Formatierung zu überschreiben muss  
> dieses mit -f forciert werden. **Achtung! Datenverlust!**
```
mkfs.xfs -f /dev/sd* 
```


Überprüfen
--
```
fsck (fisk)             gef. von TabTab zeigt die Überprüfungsmöglichkeiten an
                        zu prüfende Partitionen dürfen nicht gemountet sein
fsck -f /dev/sd* -v     repariert Partition und zeigt Arbeitschritte an
                        -v ist besonders ausführlich, kann weggelassen werden
xfs_repair /dev/sd*     repariert xfs
           -n /dev/sd*  überprüft nur ohne Reparatur
xfs_info                zeigt eingehängte xfs an
```
obwohl nach Installation von xfsprogs auch xfs angezeigt wird, ist 
es nicht möglich diese Dateisystem zu überprüfen. ext Systeme werden 
i.d.R. automatisch identifiziert.

Manche Systeme führen regelmäßige Überprüfungen automatisch durch.
```
dumpe2fs -h /dev/sd*     zeigt div. u.a. statistische Informationen für  
                         ext Partitionen an 

Mount count: n           Anz. der mounts
Maximum mount count: -1  bedeutet, dass niemals automatisch geprüft wird  
                         Momentan werden ext4 Systeme nicht für notwendig
			 befunden, regelmäßig geprüft zu werden. 

tune2fs -c 30 /dev//sd*  legt fest, nach jedem 30sten Start zu prüfen
```
> werden selten in der Praxis benötigt

mount
--
```
lsblk (list bulk)   zeigt alle Dateisysteme und die Einhängepunkte 
lsblk -o list       in übersichtlichrerer Tabellenform 
```
- mount /dev/sd* /irgendein_existierendes_Verzeichnis(mountpoint)/

> dabei werden in diesem Verzeichnis alle bisher vorhandenen Daten überdeckt  
> und es ist solange etwas darin gemountet wurde kein Zugriff mehr auf sie möglich.  
> Deshalb ist es Sinnvoll, ein leeres Verzeichnis zu wählen oder anzulegen.
```sh
umount /dev/sd* oder 
umount /mount_Verzeichnis  hängt den Dantenträger aus 
```

- Standardmäßig wird mit Lese- und Schreibrechten gemountet (rw)
- Es gibt zahlreiche optionen zu Einhängen...
```
mount -o remount,ro /dev/sd* /mountpoint/ hängt /dev/sd* aus und nur mit  
                                          Leserechten wieder ein  
mount -a  mountet alle Dateisysteme wie in /etc/fstab angegeben 
```

/etc/fstab (filesystem table)
--
diese Datei enthält Informationen über die Datenträger, die beim Betriebs-  
start automatisch eingehängt werden sollen.

Sie enthält die Parameter:
```
Dateisystem           Mount Point    Typ    Optionen      dump  pass  
<filesystem>          <mount point> <type> <options>     <dump><pass>   

/dev/sda3              /             ext4  defaults       0    1 
UUID=04c18887-eb86...  /home         auto  rw,auto,relatime 0  2  
/dev/sdb6              none          swap  sw           0    0  
/dev/sdb2              /hurtz        auto  rw,auto,user   0   0 
```
> in der Praxis sieht es meistens nicht so ordentlich aus.  
> Die Parameter stehen nicht immer unter den dazughörigen Tabellenüberschriften.  
> Das macht aber nichts, solange die Reihenfolge eingehalten wird 
> und alles vollständig ist.
```
dump   - ist immer 0 und ein veraltetes Programm, das nich 
	 mehr unterstützt wird
pass   - gibt die Reihenfolge der zu überprüfenden Datenträger an
UUID   - ist die eindeutige Identifikationsnummer eines jeden Laufwerks

Option defaults:

rw     - lesen und schreiben (read, write)
suid   - Programme mit SetUID- und SetGID-Bit können ausgeführt werden
dev    - Gerätedateien auf diesem Dateisystem werden interpretiort
exec   - Binärdateien dürfen ausgeführt werden 
auto   - das Dateisystem wird automatisdch beim Systemstart und 
         mit mount -a gemountet
nouser - das Dateisystem darf nur von root gemountet werden
async  - Schrebvorgänge können zwecks Performance-Optimierung gepuffert werden
```
Beispiel:
--
#### eingetragen in /etc/fstab:

```
<file system> <mount point> <type><options> <dump> <pass>

/dev/sdb1     /hurtz       auto  rw,noauto   0    0
```
> mountet /dev/sdb1 **nicht automatisch**, kann aber vereinfacht manuell eigehängt werden.  
> **mount /hurtz/**   erkennt das Datiesystem automatisch und bindet es sofort ein

Festplattennutzung anzeigen
--

```
df -h     - (disk free) zeigt alle gemounteten Dateisysteme
            mit -h in human readable also menschenlesbaren einheiten (k,M,G)
			ohne -h in 1k Blöcken
du -h     - (disk usage) aktuell belegter Speicherplatz des Verzeichnisses
   -ha      alle Dateien
   -hs      nur die Summe aller Dateien.
          - Als normaler user werden die Dateien ohne Berechtigung nicht
			mitgezählt, mit root-Rechten geht alles in die Summe ein.
            Dabei werden die Inhalte der Unterverzeichnisse mitgezählt.
```

Quotas
--

> ist auf keiner normalen Distro vorinstalliert.
(apt install quota)

- Speicherlimits festlegen

```
softlimit - darf temporär (Gnadenfrist, std.mäßig 7Tage)
            bis zum hardlimit überschritten werden 
hardlimit - wird nach der Gnadenfrist auf das softlimit reduziert
```                


