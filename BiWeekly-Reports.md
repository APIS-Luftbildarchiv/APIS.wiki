# BiWeekly Reports für APIS.

## Mo. 23. März 2015

### Python Skript "gdal2spatialite.py"
zum Übertrag der APIS Daten in dr aktuellen ESRI FileGDB in eine neu Spatialite DB

Mit Konfigurationsdateien (im JSON Format) ist folgendes möglich (siehe folder config):

1. Obsolete Tabellen nicht Übertragen (z.B. fo_pnt_test)
2. Obsolete Felder nicht übertragen
3. Abändern von Tabellennamen (z.B. 'kam' wird zu 'kamera' oder 'sub_fs_pnt' zu 'fundstelle_pnt')
4. Abändern von Feldnamen (z.B. 'FABRIK' zu 'fabrikat')
5. Feldtyp ändern (z.B. aus String ein Datumsfeld machen) [noch nicht implementiert]
6. neue Felder hinzufügen (z.B. target feld in film tabelle)
7. neue Tabellen einfügen und mit Inhalten befüllen:
 * Inhalte aus Konfigurationsdatei (z.B. wetter tabelle (TARWI System), target Kategorien, ...)
 * Inhalte aus bestehenden Tabellen aggregieren:
    * Einzelne Werte (unique values) aus einem Feld einer Tabelle aggregieren (z.B. projekt aus film.projekt) [noch nicht implementiert]
    * Aus verschiedenen Tabellen Einträge in einer neuen Tabelle aggregieren (z.B. fundart aus fragez, siedlung, verkehr, ... in einer Tabelle zusammengefasst)

SpatialReference = MGI; EPSG: 4312 [muss ich noch einmal genau kontrollieren]


## Geplante Reports:
* Fr. 03. April 2015
* Fr. 17. April 2015
* Fr. 01. Mai 2015
* Fr. 15. Mai 2015