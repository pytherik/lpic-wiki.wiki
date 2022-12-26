Cronjobs, Automatisierung
--

>Cronjobs sind automatisierte Aufgaben, die in wiederkehrenden Zeitabschnitten  
>regelmäßig ausgeführt werden. Sie dürfen in der Regel nur vom Administrator  
>angelegt werden, doch es gibt auch Ausnahmen, wie z.B. in Ubuntu.  


Bestehende **Cronjobs** sind in der Datei  
`/etc/crontab`  
gepeichert.

```
$ cat /etc/crontab
.
.
.
# Example of job definition:
# .---------------- minute (0 - 59)
# |  .------------- hour (0 - 23)
# |  |  .---------- day of month (1 - 31)
# |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
# |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
# |  |  |  |  |
# *  *  *  *  * user-name command to be executed
17 *    * * *   root    cd / && run-parts --report /etc/cron.hourly
25 6    * * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.daily )
47 6    * * 7   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.weekly )
52 6    1 * *   root    test -x /usr/sbin/anacron || ( cd / && run-parts --report /etc/cron.monthly )
#
```
Schreibweise am Beispiel Minute  
- **\*** jede Minute (steht für immer)
- 5 für 5 nach 
- 5-25 für 5 nach bis 25 nach jede Minute
- 5,25 für 5 nach und 25 nach
- \*/5 alle 5 Minuten

```
    0   *   *   *   * root/path/to/job  => zu jeder vollen Stunde
    5,35*   *   *   * root/path/to/job  => zu Min 5 und Min 35
 5-59/30*   *   *   * root/path/to/job  => zu Min 5 und Min 35
    */2 *   *   *   * root/path/to/job  => alle 2 Min ab Min 0
 1-59/2 *   *   *   * root/path/to/job  => alle 2 Min ab Min 1
 ```
 konkreter Eintrag:
 ```
   0  12  *  *  7  eb  cd /home/eb/  echo "Schon wieder Sonntag!" >> sonntag.txt
wird unsinnigerweise jeden Sonntag um 12:00 Uhr ausgeführt...
```
Besser ist es, die Jobs in dem dafür vorgesehenen Verzeichnis abzulegen.  
Man muss dabei darauf achten, dass in der Job-Datei die Pfadangaben   
vorhanden sind.  
```
# cat /etc/cron.d/mein-job
SHELL=/bin/sh
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin

45 13 * * *   eb  cd /home/eb  && echo "Schon wieder 13:45" >> soso.txt
```
In den Verzeichnissen
- **/etc/cron.hourly**
- **/etc/cron.daily**
- **/etc/cron.weekly**
- **/etc/cron.monthly**  

befinden sich Shell-Skripte, die zu der Zeit, die in `/etc/crontab` definiert  
ist, mit root-Rechten ausgeführt werden.  
**Es können dort auch eigene Job-Skripte platziert werden.**  
Es lassen sich die Dateien `/etc/cron.allow` als Whitelist  
oder `/etc/cron.deny` als Blacklist anlegen, in welche dann die Nutzer  
eigetragen werden.  

Ist die Berechtigung vorhanden, können Nutzer eigene Cronjobs erstellen:  
`$ crontab -e`  
öffnet einen Editor in dem dann bis auf die Angabe des Benutzernamens  
die gleiche Syntax zu befolgen ist, wie zuvor.  

In `/etc/syslog.d/50-default.con` können Zeilen einkommentiert werden  
um z.B. den crons eine eigene Log-Datei zuzweisen.  

at
--

```
$ at -help
Usage: at [-V] [-q x] [-f file] [-mMlbv] timespec ...
       at [-V] [-q x] [-f file] [-mMlbv] -t time
       at -c job ...
       atq [-V] [-q x]
       at [ -rd ] job ...
       atrm [-V] job ...
       batch

