# Tresor-Knacker

Ein Kopfrechentrainer für die 1. Sekundarschule (Niveau G). Die Lernenden sind ein Prüfteam, das im Auftrag einer Firma Tresore testet: Jeder Tresor öffnet sich nur mit richtigen Rechnungen. Hinter jeder Aufgabe steckt eine 1×1-Kernaufgabe.

## Stockwerke

| Stockwerk | Bereich | Freischaltung |
|---|---|---|
| Erdgeschoss | Grundlagen: 1×1 (Reihen, Geteilt, Lücken, Nullen, Zerlegen, Rechentricks, Prüfung) | offen |
| 1. Stock | Grundlagen: Punkt vor Strich (mit Hunderterzahlen und Klammern) | nach der Prüfung im Erdgeschoss oder mit Code |
| 2. Stock | Ganze Zahlen (Lernziele 6a und 6c: Zahlengerade, Temperaturen, Vorzeichen, Diagramme, Grundoperationen, Potenzen) | Code der Lehrperson |
| 3. Stock | Überwachungsraum: Koordinaten (Lernziele 6b.2 und 6b.3: ablesen, antippen, spiegeln, verschieben) | Code der Lehrperson |
| 4.–10. Stock | Brüche, Dezimalzahlen, Prozent, Variablen, Teiler & Primzahlen, Potenzen, Grössen umrechnen | Code der Lehrperson (Tresore folgen) |

Dazu: Einstufung beim ersten Start, Aufwärmen, Sterne, Ruf und Ränge, Goldbarren für Ausrüstung, Abzeichen, Blitzrunde, 1×1-Tafel mit Wartung.

## Lehrerbereich und Codes

Im Lehrerbereich (Link auf der Startseite) legt die Lehrperson einmal ein Passwort fest. Das Spiel zeigt dann eine Zeile `const CONFIG=…` mit Prüfsummen. Diese Zeile ersetzt die gleichnamige Zeile in `index.html`. Danach zeigt der Lehrerbereich alle Codes als QR-Code und Kurzcode zum Drucken.

## Spielstand

Der Fortschritt liegt im Browser des Geräts (mehrere Profile pro Gerät). Mit «Spielstand speichern» lässt er sich als JSON-Datei sichern und auf einem anderen Gerät wieder laden.

## Neue Tresore

Alles steckt in `index.html`. Ein neuer Tresor ist ein Eintrag in der Liste `levels` eines Stockwerks in `AREAS` (siehe Kommentar im Code). Die `id` eines Tresors oder Stockwerks nie ändern, sonst gehen gespeicherte Sterne oder Freischaltungen verloren.
