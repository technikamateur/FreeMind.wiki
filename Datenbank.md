# Neues Design
## Statische Tabellen
### logging
| timestamp | level   | message |
|-----------|---------|---------|
| DateTime (Integer)     | Integer | Text    |

## Weitere Tabellen - Automatische Verwaltung
Jede weitere tabelle ist einem Property zugeordnet und speichert dessen wert im Zeitlichen verlauf.
In Zukunft werden auch Tabellen fuer Persistent Actions eingefuehrt werden.
Eine genaue aufstellung der Tabellen kann der Datei `FreeMind/models.py` entnommen werden und wird hier aufgefuehrt, sobald jemand lust dazu hat.

# Altes Design
## Tabellen
### logging
| timestamp | level   | message |
|-----------|---------|---------|
| DateTime (Integer)     | Integer | Text    |

### memory
| drive   | name | mem     | smart |
|---------|------|---------|-------|
| Integer | Text | Integer | Text  |

### actionlog
| client  | variety | content |
|---------|---------|---------|
| Integer | Integer | Text    |