# Der LINUX Systemstart
- **BIOS/UEFI** initialisiert den Start der Maschine
- **MBR** startet den Bootloader, bei Linux Grub
- **GRUB/GRUB2** startet initrd

![Systemstart](vimwiki/img/systemstart.png)
- **initrd** (initial ramdisk): Minimal Kernel
  - notwendige Kernelmodule identifizieren die die gefundene Hardware  
    unterstützen und mounten
- **Linux-Kernel** - **vmlinuz**
  - Linux *ist* der Kernel. Von diesem aus weden alle weiteren Programme  
	geladen.
  - das Betriebssystem ist dadurch **modular**
  - zum Starten dieser Programme wird der **Init** Prozess initiiert
- **Init (PID1)** 
  - prüft die System-Konfigurationsdateien
  - ermittelt die Parameter für den System-Start
    - **Systemlevel** oder **Runlevel**
	- Programme die zur Verfügung stehen sollen (shell, GUI, Systemdienste usw.)
- **Init-Syteme** sind
  - **sysVinit** war Jahrelang in Benutzung, nur noch in wenigen Distros zust.
  - **upstart** - von Canonical, Standart z.B. in Ubuntu
  - **systemd** derzeit am verbreitetsten, jetzt auch in Debian und Ubuntu
  
