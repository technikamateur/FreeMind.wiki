# Entwicklung:
### Was ist vorerst fertig (Module)?

- gethdd.sh
- autorecycle.sh
- newdb.py
- fmmain.py
- autobackup.sh

### Was ist fertig, aber noch nicht implementiert?

* sudoer list wird für rsync verändert!
* Integration Speicheranzeige in HTML → via python template oder doch django? -> vorerst über eine php Integration, die auf eine seperate sqlite3 Datenbank zugreift.
* fmmain.py benötigt nach Abschluss von *newdb.py* eine Anpassung der sys.args und der zugehörigen Befehle - fmmain.py überhaupt nötig?
* Vor Übertragung nach *LF* konvertieren -> Fehlgeschlagen. Zerstört Bilder! :x:

### Was ist gerade wirklich in Entwicklung?
#### HTML-PHP, speziell die Speicheranzeige
Hierzu greift PHP auf eine sqlite3 Datenbank zu, die von python erstellt wird. (Aktuell nicht der Fall) Struktur:

| drive   | name   | percent   | smart         |
|---------|--------|-----------|---------------|
| 1       | System | 58        | green oder orange |

- **.big.green** etc stimmt nicht -> siehe Firchow

### Was ist gerade in Entwicklung?

* /etc/cron.d statt crontab!
* Daten (Ereignisse, Fehler und Frage, ob Backup überprüfen oder nicht) an Server übertragen → wie? Oder besser überhaupt? Vielleicht greift Weboberfläche direkt darauf zu? Andererseits wäre eine Datenbank mit allen Informationen erstrebenswert. Datenbank mit über Netzwerk ‚teilbar‘? -> erfolgt via *index.php* auf Server - weiterlaitung an fmmain.py
  * Lösung: BPI fragt Informationen bei Server ab via php-fpm - Aber was ist, wenn Server offline?
* Erkenne, wenn eine Festplatte ersetzt wurde (anhand UUID)
* How to update? Update-Server oder via git?
* Autobackup (auf BPI) bedarf einer Anpassung auf php-Modell
* Errors nach Bestätigung aus Datenbank entfernen
* Erkennen, welche HDD ausgefallen ist -> UUID abfragen
- Datenbank für PHP enthält Informationen, wie Farbe des Kreises und wenn ausgefallen eine 0. -> Sprich PHP denkt nicht, sondern zeigt nur an.
- Update auch über Github, subdomain von TA oder IGF-Onlineserver?

### Zukünftige Funktionen

* erkennen, welche Festplatte zu welchem Server gehört - neu Spalte in Tabelle oder so - kommt später rein, um release nicht zu verzögern
* Bei Fehlfunktion oder Festplattenwarnung oder -ausfall E-Mail an Falko
* Setup – Crontab ANpassung
* Banana Pi soll anhand der FM DB feststellen, wann ein Update gemacht werden soll. Funktion timediff wichtig!
* Smart Status aller HDD‘s auslesen und in Webinterface darstellen → wie? Wo?
* Mit *ethtool* die Geschwindigkeit ermitteln, anzeigen und bewerten
* Samba acl?!
* Percentage circles auf blue und rot ändern!
* border-box für zukünftige Zentrierung der Kreise (manuelles Zentrieren entfällt) - erster Schritt, eine belibige Anzahl von Festplatten im System zu haben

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

# Anmerkung aus Tübingen

* Wechsel von gefloateden Elementen zu felx-box (grird)
* Anpassung der reflex.min: auskommentieren von box-sizing, da das den percentage circle zerstört. --> Dies scheint ein inherit Problem zu sein – nach einer anderen Lösungsmöglichkeit suchen!! Folge: refelx.min ist nicht mehr original. Das muss vermerkt werden.
* Meinestyles.css nach Praktikum bei nemo überarbeitungsbedürftig. Wird zukünftig ersetzt durch fmstyles.css
* Aus Kompatibilitätsgründen in Zukunft keine Google Fonts mehr –Verdana sollten ein ähnliches Ergebnis erzielen – keep it simple!
* Grid Klassen mit Angaben, wie xs usw. versehen um Kompatibilität auf diversen Monitoren zu gewährleisten.
* Reflex grid in integrated frameworks and projects einfügen. Lizenz?!
* Favicon in Wurzelverzeichnis verschoben
* Favicon ist kaputt. Einfach neu generieren in 32x32
* E-Mail für Benachrichtigung muss in einer Config geändert werden können, allgemein muss die gesamte Funktion erst einmal implementiert werden
* Index.php muss umbenannt werden. Zwei index Dateien in einem Ordner gehen einfach nicht
* Bootstrap enthält auch viele zusätzliche Styles u.a. normalize und eine Anpassung der body Schrift - Entfernung ist schwierig, aber ist sie nötig (spätere Versionen)
* Server.php und bananapi.php werden zu master und slave umbenannt
* Lösung für das Problem, dass es master und slave gibt – Was, wenn es mehr als einen oder keinen slave gibt?
* Erstellung eines fertigen Banana Pi Image – mit Bananian 16.04 und allen FreeMind tools. Damit lässt sich der BPI sofort betriebsbereit machen
* Überlegen, was für eine Massentauglichkeit möglich wäre. Bsp: cron, etc. erst starten, wenn eine Config exisistiert, eine Konfiguration mittels Webinterface zulassen, … - ist aber sehr weit Zukunft
* Diese Liste nach Priorität sortieren/farbig machen …