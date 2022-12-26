find
-
```
find . -name "blabla" in Anführungszeichen, damit blabla nicht als 
                      shell-command interpretiert werden kann.
                      Wildcards (*) funktionieren bei Verwendung von find.
       -type f        files
             d        directories
             
       -size +/-...   größer, kleiner ...k, M, G
	   
       -mmin +/-...   modified more or less than ... minutes
       -mtime +/-...                             ... days
       -amin, -atime  access minutes, access days
       -cmin, -ctime  changed minutes, changed days

       -empty         leere suchen
```
