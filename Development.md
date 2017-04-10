### Was ist fertig (Module)?

* gethdd
* autorecycle

### Was ist fertig, aber noch nicht implementiert?

* spacegrabber → bedarf Überarbeitung in libary.py, wenn Speichergröße 0G, dann Hardwaredefekt oder Festplatte leer
  * spacegrabber wird ersetzt durch *gethdd.sh* :white_check_mark:
  * Oben genannte Aufgabe wird libary.py übernehmen -> doch nicht. Entfällt aufgrund der S.M.A.R.T. Informationen :white_check_mark:
* Integration Speicheranzeige in HTML → via python template oder doch django? -> vorerst python template :white_check_mark:
* dbase.py benötigt dringend eine Überarbeitung -> wird ersetzt durch newdb.py :white_check_mark:
* fmmain.py benötigt nach Abschluss von *newdb.py* eine Anpassung der sys.args und der zugehörigen Befehle
* Vor Übertragung nach *LF* konvertieren -> Fehlgeschlagen. Zerstört Bilder! :x:

### Was ist gerade wirklich in Entwicklung?
#### python HTML template
* Es sollte eine globale *disks.conf* im folgenden Format: :white_check_mark:

| device   | filesystem   | drive-name |
|----------|--------------|------------|
| /dev/sda | btrfs        | Backup-HDD |

* *gethdd.sh* wird *diskchecker.sh* und *spacegrabber.sh* ersetzen. :white_check_mark:

### Was ist gerade in Entwicklung?

* Daten (Ereignisse, Fehler und Frage, ob Backup überprüfen oder nicht) an Server übertragen → wie? Oder besser überhaupt? Vielleicht greift Weboberfläche direkt darauf zu? Andererseits wäre eine Datenbank mit allen Informationen erstrebenswert. Datenbank mit über Netzwerk ‚teilbar‘? -> erfolgt via *index.php* auf Server - weiterlaitung an fmmain.py
  * Lösung: BPI fragt Informationen bei Server ab via php-fpm - Aber was ist, wenn Server offline?
* Erkenne, wenn eine Festplatte ersetzt wurde (anhand UUID)
* How to update? Update-Server oder via git?
* Autobackup (auf BPI) bedarf einer Anpassung auf php-Modell
* Errors nach Bestätigung aus Datenbank entfernen
* Erkennen, welche HDD ausgefallen ist -> UUID abfragen

### Zukünftige Funktionen

* Bei Fehlfunktion oder Festplattenwarnung oder -ausfall E-Mail an Falko
* Setup – Crontab ANpassung
* Banana Pi soll anhand der FM DB feststellen, wann ein Update gemacht werden soll. Funktion timediff wichtig!
* Smart Status aller HDD‘s auslesen und in Webinterface darstellen → wie? Wo?
* Mit *ethtool* die Geschwindigkeit ermitteln, anzeigen und bewerten
* Samba acl?!

### kleines Schmierblatt:

* **Ein Umstieg auf Python Django wird füre ein flüssiges Webiterface unumgänglich!**
* Argumente für index.php:
  * 1 = Backup durchgeführt → Später Anzahl geänderte Dateien
  * 2 = Backup durchführen?
  * 3 = Letztes Freemind update
  * 4 = letztes OS update
  * 5 = Speicherplatz SD und HDD (erst später, zweite get variable)
* Argumente für updatelog Tabelle in DB, Spalte updatetyp:
  * 1 = FreeMind master Update
  * 2 = FreeMind slave Update
  * 3 = OS master Update
  * 4 = OS slave Update
* Klärung, wie oft Backup auf BPI
* Snapshots mit Snapper doch sinnvoll, bzw. Snapper ungeeignet für Weboberfläche?!
* Banana Pi: was tun, wenn Server nicht erreichbar ist?
* Wenn ein Fehler beim Abruf von Daten auftritt, weil Daten nicht geschrieben (Backup durchführen odern nicht); Funktion softrepair (mit Standardwerten füllen), dann hardrepair (db löschen und neu erstellen)
* Ordner Problem
* Privatordner mit seperater Freigabe
* Vorlagen Ordner schützen
* fstab über (Part-)UUID?
* BtrFS nofail - Funktion?
* Snapshots mit Snapper
* Duplikate finden via checksum
* Thumbs.db und Office-Reste löschen/verhindern
* e2label/btrfs fi label
* Handbuch Windows Arbeitsgruppe ändern, Heimnetzwerk - nicht öffentliches Netzwerk