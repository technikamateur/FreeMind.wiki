### BPI:
* fragt Master nach Do Backup?
* gibt Feedback Backup success/failed
* meldet HDD-Error
* meldet update success/failed


### Master:
* SMART aller HDD's abrufen (=Farbe der Kreise im Interface) + Critical Mail, wenn bad ist
* Speicherplatzbelegung abrufen (=Größe der Kreise im Interface) + Warning Mail, wenn >80% und Critical bei >90%
* Prüfen, ob alle HDD's online sind - Critical Mail, wenn nicht
* Updates durchführen - Info Mail, wenn erfolgreich, sonst critical
* Papierkorb-Verwaltung und Cleaning
* Aktionen über webinterface:
  * Herunterfahren
  * Neustart
  * Dateisysteme prüfen


#### Schmanckerl:
* Wenn Speicher über 90% belegt (egal welche HDD), Samba stoppen
* Aktionen über Webinterface mit Passwort schützen
* Festplatten über Webinterface formatieren und partitionieren (ferne Zukunft, vllt. auch gar nicht)