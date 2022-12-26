LVM (Logical Volume Manager)
-  
Erschafft eine Abstraktionsebene zwischen Physical Volumes und deren  
Partitionen und den Dateisystemen.Man fasst mehrere Physical Volumes als  
Volume Groups zusammen und und legt darin individuell Logical Volumes an.
> ist auf UNIX bzw. LINUX beschränkt  
> unter Windows existiert der Dynamische Datenträger mit ähnlichem Konzept
#### Vorteile gegenüber klassischer Partitionierung:
- ist flexibler als die normale Aufteilung der Festplatten und Datenträger
- Logical Volumes sind nicht an die größe des Datenträgers gebunden, auf  
  welchem sie erstellt wurden
- LV's können sicherer vergrößert oder verkleinert werden  
  - minimierung des Risikos von Datenverlust
- können mehrere Datenträger umfassen (Volume Group)
- unterstützt RAID zur Ausfallsicherheit (hard- und softwarebasiert)
- Snapshots von Volumes können erstellt werden (der Zustand des Systems  
  zum Zeitpunkt der Erstellung)
  - dient zu Wiederherstellung
  - ist kein Backup
- LV-Mirroring (zwei Physical Volumes spiegeln ein Logical Volume)
#### Beispielpartitionierung mit Einhängepunkten:

![lvm](https://user-images.githubusercontent.com/62411607/209525918-acae54c0-3418-47f6-9711-197139eec81d.png  

> In CentOs ist LVM bereits vorinstalliert

unter Ubuntu:
```
~# apt-get install lvm2
```
#### Erstellen der Partitionierung
- **pvcreate** macht die Laufwerke für den LVM verfügbar
```
~# pvcreate /dev/sdb1
   .
   .
~# pvcreate /dev/sdc3
``` 


- **pvs** gibt eine Liste der Laufwerke aus
```
~# pvs

PV         VG     Fmt  Attr PSize   PFree 
  /dev/sda2  centos lvm2 a--  <19,00g     0 
  /dev/sdb1         lvm2 ---    3,00g  3,00g
  /dev/sdb2         lvm2 ---    3,00g  3,00g
  /dev/sdb3         lvm2 ---   <4,00g <4,00g
  /dev/sdc1         lvm2 ---    3,00g  3,00g
  /dev/sdc2         lvm2 ---    3,00g  3,00g
  /dev/sdc3         lvm2 ---   <4,00g <4,00g
```
- **vgcreate name vol1 vol2** erstellt Volume Group 'name'
```
~# vgcreate system /dev/sdb1 /dev/sdc1
~# vgcreate storage /dev/sdb2 /dev/sdb3 /dev/sdc2
```
- **vgs** listet die Volume Groups
```
~# vgs

 VG      #PV #LV #SN Attr   VSize   VFree 
  centos    1   2   0 wz--n- <19,00g     0 
  storage   3   0   0 wz--n-  <9,99g <9,99g
  system    2   0   0 wz--n-   5,99g  5,99g
```
- **lvcreate -Lsize[m|UNIT] -n name vgname** kreiert Logical Volume 'name'  
  aus Volume Group 'vgname'
```
~# lvcreate -L3g -n home system
~# lvcreate -L3g -n hurtz storage
~# lvcreate -L4g -n video storage
```
- **lvs** listet Logical Volumes
```
~# lvs

LV    VG      Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root  centos  -wi-ao---- <17,00g                                                    
  swap  centos  -wi-ao----   2,00g                                                    
  hurtz storage -wi-a-----   3,00g                                                    
  video storage -wi-a-----   4,00g                                                    
  home  system  -wi-a-----   3,00g   
```
- **pvdisplay [volume]** liefert ausführliche Infos zu Physical Volumes
```
~# pvdisplay

  --- Physical volume ---
  PV Name               /dev/sdb1
  VG Name               system
  PV Size               3,00 GiB / not usable 4,00 MiB
  Allocatable           yes (but full)
* PE Size               4,00 MiB 
  Total PE              767
  Free PE               0
  Allocated PE          767
  PV UUID               ScCRaB-cn0r-y1m1-m08M-BLh2-NGaj-jNrnon
```
> \* die Zeile PE Size 4,00 MiB (Physical Extension)  
> virtuelles Pendant zu den Sektoren einer Festplatte (Speichereinheit)  
> wird vom LVM automatisch verwaltet

- **vgdisplay** [volume group] 
- **lvdisplay** [logical volume]
  - listen analog zu pvdisplay ausführliche Infos zu Volume Group(s) und  
	Logical Volume(s)
#### Formatieren der Logical Volumes
> Für die dynamischen Speicherverwaltung (vergrößern und verkleinern)  
> sind die Dateisysteme unterschiedlich gut geeignet.  
> xfs lässt nur Vergrößern zu  
> ext4 muß ausgehängt sein, bevor es geändert wird

- wie auch bei der klassischen Partitionierung benutzt man auch hier    
  den Befehl **mkfs.FS volume**
  
```
~# mkfs.ext4 /dev/system/home
~# mkfs.ext4 /dev/storage/video
~# mkfs.ext4 /dev/storage/hurtz
```
- **hurtz** kann ins dafür angelegte Verzeichnis gemountet werden
```
~# mount /dev/storage/hurtz /hurtz/
```
```
~# mount | grep hurtz
/dev/mapper/storage-hurtz on /hurtz type ext4 (rw,relatime,seclabel,data=ordered)
```
> hier findet eine Übersetzung nach **/mapper/storage-hurtz** statt bevor  
> auf **/hurtz/** gemountet wird
- mountpoints müssen vor dem mounten erstellt werden und können beliebig  
  benannt werden  
  
```
~# mkdir /videobearbeitung
~# mount /dev/storage/video /videobearbeitung/
```
- bevor das neue **/dev/system/home/** Volume ins existierende /home Verzeich-  
  nis gemountet werden kann, müssen bereits existierende Einträge daraus  
  gesichert und nach dem mounten dorthin zurückkopiert werden
  
```
~# tar -cf homeverzeichnisse.tar /home
~# mount /dev/system/home /home
~# cp homeverzeichnisse.tar /
~# cd /
/# tar xf homeverzeichnisse.tar 
/# ls /home
asterix  eb  idefix  lost+found  obelix
```
#### Volume Groups und Logical Volumes erweitern
- **vgextend vgname neues Volume** erweitert 'vgname' um 'neues Volume'
- **lvresize -L size[m|UNIT] logical Volume**  
  - legt die neue Größe für 'logical Volume' absolut fest
  - sie kann auch relativ geändert werden mit +/- size[m|UNIT]  
	es ist aber die absolute Variante empfehlenswert, da weniger Fehleranfällig
	
```
/# vgextend storage /dev/sdc3
/# umount /videobearbeitung
/# fsck.ext4 /dev/storage/video

e2fsck 1.42.9 (28-Dec-2013)
/dev/storage/video: clean, 11/262144 files, 53326/1048576 blocks

/# lvresize -L 9g /dev/storage/video

 Size of logical volume storage/video changed from 4,00 GiB (1024 extents) to 9,00 GiB (2304 extents).
  Logical volume storage/video successfully resized.

```
- es muss nun auch noch das Dateisystem erweitert werden:  
  - auch hier ist ein Filecheck notwendig
```
/# resize2fs /dev/storage/video 9g

resize2fs 1.42.9 (28-Dec-2013)
Please run 'e2fsck -f /dev/storage/video' first.

/# e2fsck -f /dev/storage/video 

e2fsck 1.42.9 (28-Dec-2013)
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
/dev/storage/video: 11/262144 files (0.0% non-contiguous), 53326/1048576 blocks

/# resize2fs /dev/storage/video 9g

resize2fs 1.42.9 (28-Dec-2013)
Resizing the filesystem on /dev/storage/video to 2359296 (4k) blocks.
The filesystem on /dev/storage/video is now 2359296 blocks long.

/# mount /dev/storage/video /videobearbeitung
```
#### Verkleinern
> zu beachten ist hier, dass ein Dateisystem niemals größer ausgelegt sein  
> darf als sein Datenträger. D.h. es muss beim Verkleinern zuerst das  
> Dateisystem verkleinert werden und dann die Partition!

#### Snapshots erstellen
> Ähnlich wie bei Virtuellen Maschinen ist es im LVM möglich, zu jedem Zeit-  
> punkt einen Snapshot des aktuellen Systems zu erstellen. Damit lässt sich  
> später dieser Stand wiederherstellen. Snapshots vereinfachen auch das  
> Erstellen von Backups. Ein Snapshot *ist kein* Backup!

- **lvcreate -L 1g -s -n snapname original Volume** erstellt unter 'snapname'  
  einen Snapshot des Volumes 'original Volume'
```
~# lvcreate -L 1g -s -n snaphurtz storage/hurtz 
~# lvs
  LV        VG      Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root      centos  -wi-ao---- <17,00g                                                    
  swap      centos  -wi-ao----   2,00g                                                    
  hurtz     storage owi-aos---   3,00g                                                    
  snaphurtz storage swi-a-s---   1,00g      hurtz  0,01                                   
  video     storage -wi-a-----   9,00g                                                    
  home      system  -wi-ao----   3,00g                
```
> hier wird von /dev/storage/hurtz ein Snapshot namens snaphurtz erstellt.  
> Es befindet sich in /dev/storage unter diesem Namen und registriert ab  
> sofort alle Änderungen im System bis zur Größe von 1 GB. Übersteigen  
> die Änderungen diesen Wert wird er ungültig.Spalte Data% zeigt den Stand  
> der Anderungen in Prozent.

- ein Snapshot lässt sich mounten 
```
~# mkdir /mnt/snaphurtz
~# mount /dev/storage/snaphurtz /mnt/snaphurtz/
```
- **lvconvert --merge snap volume** stellt den Zustand von 'snap volume'  
  für das dazugehörige Dateisystem wieder her
```
~# lvconvert --merge storage/snaphurtz
```
- nach der Wiederherstellung wird der Snapshot gelöscht
- wenn im Moment der Wiederherstellung Snapshot und das dazugehörige  
  Dateisystem ausgehängt sind, muss kein Neustart erfolgen um die Änderungen  
  zu sehen
  
LVM entfernen
-
> die Reihenfolge der Schritte ist denen der Erstellung des Systems  
> entgegengesetzt
```
~# lvs
  LV    VG      Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root  centos  -wi-ao---- <17,00g                                                    
  swap  centos  -wi-ao----   2,00g                                                    
  hurtz storage -wi-ao----   3,00g                                                    
  video storage -wi-a-----   9,00g                                                    
  home  system  -wi-a-----   3,00g                                                    
~# vgs
  VG      #PV #LV #SN Attr   VSize   VFree
  centos    1   2   0 wz--n- <19,00g    0 
  storage   4   2   0 wz--n-  13,98g 1,98g
  system    2   1   0 wz--n-   5,99g 2,99g
~# pvs
  PV         VG      Fmt  Attr PSize   PFree   
  /dev/sda2  centos  lvm2 a--  <19,00g       0 
  /dev/sdb1  system  lvm2 a--   <3,00g       0 
  /dev/sdb2  storage lvm2 a--   <3,00g       0 
  /dev/sdb3  storage lvm2 a--   <4,00g 1020,00m
  /dev/sdc1  system  lvm2 a--   <3,00g    2,99g
  /dev/sdc2  storage lvm2 a--   <3,00g       0 
  /dev/sdc3  storage lvm2 a--   <4,00g 1012,00m 
```
- zuerst müssen alle LV's augehängt sein
- **lvremove logical volume** entfernt 'logical volume'
```
~# lvs
  LV    VG      Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root  centos  -wi-ao---- <17,00g                                                    
  swap  centos  -wi-ao----   2,00g                                                    
  hurtz storage -wi-ao----   3,00g                                                    
  video storage -wi-a-----   9,00g                                                    
  home  system  -wi-a-----   3,00g                                                    

~# lvremove storage/video
~# lvremove storage/hurtz

~# lvs
  LV   VG     Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root centos -wi-ao---- <17,00g                                                    
  swap centos -wi-ao----   2,00g                                                    
  home system -wi-a-----   3,00g     ~# lvremove system/home
```
- **vgremove volume group** entfernt 'volume group'
```
~# vgs
  VG      #PV #LV #SN Attr   VSize   VFree 
  centos    1   2   0 wz--n- <19,00g     0 
  storage   4   0   0 wz--n-  13,98g 13,98g
  system    2   1   0 wz--n-   5,99g  2,99g

~# vgremove system
~# vgremove storage

~# vgs
  VG     #PV #LV #SN Attr   VSize   VFree
  centos   1   2   0 wz--n- <19,00g    0
```
- **pvremove physical volume** entfernt 'physical volume'
```
~# pvs
  PV         VG     Fmt  Attr PSize   PFree 
  /dev/sda2  centos lvm2 a--  <19,00g     0 
  /dev/sdb1         lvm2 ---    3,00g  3,00g
  /dev/sdb2         lvm2 ---    3,00g  3,00g
  /dev/sdb3         lvm2 ---   <4,00g <4,00g
  /dev/sdc1         lvm2 ---    3,00g  3,00g
  /dev/sdc2         lvm2 ---    3,00g  3,00g
  /dev/sdc3         lvm2 ---   <4,00g <4,00g

~# pvremove /dev/sdb1
~# pvremove /dev/sdb2
~# pvremove /dev/sdb3
~# pvremove /dev/sdc1
~# pvremove /dev/sdc2
~# pvremove /dev/sdc3

~# pvs
  PV         VG     Fmt  Attr PSize   PFree
  /dev/sda2  centos lvm2 a--  <19,00g    0 
```


