Ubuntu 20.04 / 21.10

# Benutzerverwaltung
Orte:
- /etc/login.defs 
- /etc/adduser.conf 
- /etc/group
- /etc/skel 
- /etc/default/useradd
- /etc/passwd
- /etc/shadow

Einträge können mit **getent** eingesehen werden:
- getent passwd user
- getent group user
- getent shadow user

adduser (perl-script mit Passwortintegration)
---
*empfohlenes Tool zur Benutzererstellung*

* **adduser user**  fragt alle relevanten Einträge interaktiv ab,  
  - voller Name, 
  - Raum Nr., 
  - Telefonnummern  
  - Passworterstellung ([GECOS : General Electric Comprehensive Operation System](http://www.redhat.com/sysadmin/linux-gecos-demystified))     
- **adduser user group** fügt user eine Gruppe hinzu (auch sudo)

- **deluser --remove-all-files user** löscht alles von user Systemweit

Das default-Verhalten von adduser und deluser kann in den Dateien
**/etc/adduser.conf** und **/etc/deluser.conf** justiert werden

- **chage -l user**            zeigt Einträge für user aus passwd in 
                         gut lesbarer Form an
- **chage user**        Ändern der Einträge mit Eingabeaufforderung

                 
useradd, usermod
---
~# **useradd -m -s /bin/bash -c "Kommentar, Bezeichnung" user**

- **-m** legt das /home/user Verzeichnis an und kopiert /etc/skel hinein
- **-s** bezeichnet die defaul shell: /bin/sh. 
		   Eintrag in /etc/default/useradd (/etc/adduser.conf)
- **useradd -D** zeigt eingetragene Werte aus /etc/default/useradd an

- **usermod -g Hauptgruppe -G Gruppe** 
- **usermod -g GID -G andere,Gruppen** usw. modifiziert einen User

  -  *passwd user nicht vergessen*, sonst erscheint user nicht auf dem Anmeldebildschirm 
- userdel -r user  User löschen

Gruppen (GID, UID)
---
*Bevor einem User eine neue Gruppe zugewiesen wird muss diese existieren:*

* **groupadd -g GID name (groupadd -g 666 hexe)**
  * erstellt Gruppe incl. GID
* **groupadd name**        
  * erstellt Gruppe, GID wird automatisch vergeben

* **useradd -m -u 666 -g 666 -G andere,Gruppen -c "Bibi reitet Besen" bibi**

  * mit -u wird hier auch die UID von bibi auf 666 gesetzt!

* **groupdel GID o. groupname** 
  * geht nur, wenn kein Mitglied mehr vorhanden ist

* Mitglieder der Gruppen können in **/etc/group** editiert werden
siehe auch **adduser user group**

