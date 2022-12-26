USB-Speichersticks
-
- **lsusb** zeigt alle aktuell angeschlossenen USB Geräte an
  - umfasst auch die inernen **root hubs**, also die Anschlüsse


Wird ein USB Stick (oder sonstige Peripherie) angeschlossen, werden vom Kernel  
Meldungen und Statusangaben angefertigt, die man mit dem Befehl  
- **dmesg**  

auslesen kann. Dort stehen alle Meldungen seit dem Systemstart, deshalb ist  
die Anzeige sehr umfangreich.  
Wenn man detailliertere Informationen benötigt:
```
~$ usb-devices
    .
    .
T:  Bus=03 Lev=01 Prnt=01 Port=00 Cnt=01 Dev#=  2 Spd=480 MxCh= 0
D:  Ver= 2.00 Cls=00(>ifc ) Sub=00 Prot=00 MxPS=64 #Cfgs=  1
P:  Vendor=059b ProdID=047b Rev=01.00
S:  Manufacturer=Iomega
S:  Product=Iomega eGo HDD
S:  SerialNumber=1A9700125FFF
C:  #Ifs= 1 Cfg#= 1 Atr=c0 MxPwr=2mA
I:  If#=0x0 Alt= 0 #EPs= 2 Cls=08(stor.) Sub=06 Prot=50 Driver=usb-storage
    .
    .
    .
```
**lsmod** zeigt daß die Module  
- **uas** - USB Attached SCSI, wurde für USB 3.0 eingeführt, abwärtskompatibel  
- **usb_storage** 

geladen wurden.

Weitere Module zur USB Unterstützung sind:
- OHCI - Open Host Controller Interface USB 1.1
- UHCI - Universal HCI USB 1.1 (Lizenzpflichtig)
- EHCI - Enhanced HCI USB 2.0
- XHCI - Extensible HCI USB 3.x

**lspci** zeigt die am Motherboard angeschlossenen Geräte incl. USB Hubs  

UDEV Geräteverwaltung
-
UDEV läuft als Hintergrundprozess.    
Meldungen des Kernels zu **Hot-Plug Events** werden als  
- **uevents**  

**Hot-Plug Komponenten** sind u.a.  
- **eSata** externe Festplatten  
- **CD, DVD** optische Medien
- **interne Festplatten** z.B. in Hot-plugging ausgelegten Serversystemen  

Normale PCI Geräte sind Cold-Plug devices und können nur im ausgeschalteten  
Zustand gewechselt werden.
> Es kommt immer auf das System an, welche Komponenten Hot-pluggable sind.  
> In manchen Serversystemen ist sogar der RAM Hot-pluggable.
  
bezeichnet. Diese werden vom **udev-daemon** im dynamisch erzeugten  
Kernelverzeichnis **/sys** abgefangen und ausgewertet.  
Sie können im Betrieb mitgelesen werden; mithilfe des Befehls:
```
~$ udevadm monitor --property
monitor will print the received events for:
UDEV - the event which udev sends out after rule processing
KERNEL - the kernel uevent

```
Die Regeln, nach denen udev arbeitet sind fest aber können unter

- **/etc/udev/rules.d**
- **/lib/udev/rules.d**

konfiguriert und erweitert werden.  
Sie haben Nummern zur alphanumerischen Sortierbarkeit und werden nach  
dieser Reihenfolge abgearbeitet.

d-bus
-
**IPC** Interprozesskommunikation (interprocess communication)

Wird als Middleware bezeichnet und spielt eine Vermittlerrolle, indem er  
eine Programmbiliothek bereitstellt, die Prozesse untereinander über einen  
logischen Bus kommunizieren lässt. Er orientiert sich an den Bedürfnissen von  
Desktopumgebungen, läuft aber auch in Umgebungen ohne grafische Oberfläche.  



Ohne ihn müssten die Prozesse jeweils über eigene Schnittstellen direkt  
miteinander kommunizieren. Diese Methode ist ineffizient und unzuverlässig.

Er besteht aus drei komponenten:
- **dbus-daemon**
- **libdbus**, der Bibliothek
- **dbus Protokoll**

udev liefert Informationen zu Hot-pluggin events und der dbus gibt am Beispiel  
von Speichergeräten diese an den Dateimanager weiter. Dadurch werden sie  
für den Anwender sofort sichtbar und nutzbar gemacht.
> Der dbus muss nicht konfiguriert werden.
