ℍ&ℍwt - HuH Extensions for webtrees - Family Tree Assistant
============================

[![Latest Release](https://img.shields.io/github/v/release/huhwt/huhwt-fta)][1]
[![webtrees major version](https://img.shields.io/badge/webtrees-v2.2-green)][2]
[![Downloads](https://img.shields.io/github/downloads/huhwt/huhwt-fta/total)]()

**Deutsch** (Original) . [English](./README.md) (Translated by DEEPL)

# Erweiterungen für Webtrees-Admin-Aktionen
 * A) Überprüfung und Anzeige doppelter Personen in der Datenbank – **MTV** – MultTreeView
 * B) Überprüfung und Anzeige nicht verwandter Personen in der Datenbank – **UIC** – UnrelatedIndividualsCheck

Dies ist ein Webtrees 2.2-Modul – es kann nicht mit Webtrees 2.1 verwendet werden.

Achtung:
~~~
  Dieses Modul erfordert ein System mit PHP 8.3 oder höher.
~~~

## Beschreibung
------------

In der **Verwaltung**-Ansicht befindet sich ein der Bereich **Stammbäume**, welcher die in Ihrer **Webtrees**-Installation abgebildeten Stammbäume auflistet; klick auf einen Stammbaum öffnet die Ansicht **Stammbäume verwalten**. In dieser Ansicht gibt es einen Abschnitt, welcher Funktionen zur Überprüfung der Genealogie-Daten bietet. Zwei dieser Funktionen - **Finde Duplikate** und **Finde unverbundene Personen** - wurden verbessert und erweitert, indem zusätzliche Informationen und Aktionen angezeigt werden. Die hier angebotenen Funktionen ersetzen/überlagern die in Webtrees eingebauten Funktionen.

### Finde Duplikate - MTV
Dieses Modul deckt alle Funktionen des früheren **huhwt-mtv** ab (welches künftig nicht mehr separat gepflegt wird), wie [hier](./README-MTV.de.md) beschrieben.

### Finde unverbundene Personen - UIC 
Dieses Modul führt eine neu gestaltete Ansicht „ℍ Finde unverbundene Personen“ ein.

Die Übersicht ist erweitert um Angaben zu den Anzahlen der jeweils gelisteten Personen. Aufgeführt werden
 * Gesamtzahl Personen im Stambaum
 * Gesamtzahl Personen verbunden mit der Startperson
 * Anzahl der nicht mit der Startperson verbundener Personen

Die Ansicht lässt sich dahingehend steuern, dass man
 * auch die verbundenen Personen komplett mit auflistet (im Default werden nur die unverbundenen gezeigt)
 * bei den angezeigten Personen auch Alias-Namen mit anzeigt
 * die Ansicht aufsteigend nach Anzahl der Personen in den identifizierten Gruppen sortiert (im Default werden die Gruppen in der Reihenfolge gezeigt, welche sich aus dem Durchlaufen der Datenbank ergab)

##### Hinweis:
##### Wenn das Erweiterungsmodul [‚huhwt-cce‘](https://github.com/huhwt/huhwt-cce) installiert/aktiviert ist, können Sie die angezeigten Personen zum „ℍ Sammelbehälter“ hinzufügen. Diese Option wird durch ein Einkaufskorb-/Einkaufwagen-Symbol in der Ansicht dargestellt.

Installation und Upgrading
--------------------------

... auf die übliche Art und Weise: Laden Sie die Zip-Datei herunter, entpacken Sie sie in das modules_v4-Verzeichnis, und das war's. Man sollte die vorhandene Version vorher komplett entfernen.

Danksagung
--------------------------

Fürs Test, Anregungen und Kritik besonderen Dank an Hermann Harthentaler.

Danke für die Übersetzung ins Niederländische an TheDutchJewel.

Danke für die Übersetzungen ins Catalanische und Spanische an BernatBanyuls.

Development
-------------------------

[TODO]

...

Fehler und Funktionswünsche
---------------------------
Sollten Sie auf Fehler stoßen oder einen Funktionswunsch für dieses Theme haben, können Sie [ein neues Ticket erstellen][3].

[1]: https://github.com/huhwt/huhwt-fta/releases/latest
[2]: https://webtrees.net/download
[3]: https://github.com/huhwt/huhwt-fta/issues?state=open
