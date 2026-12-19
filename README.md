# Tresor-Knacker

Ein Kopfrechentrainer für die 1. Sekundarschule (Niveau G). Die Lernenden sind ein Prüfteam, das im Auftrag einer Firma Tresore testet: Jeder Tresor öffnet sich nur mit richtigen Rechnungen. Hinter jeder Aufgabe steckt eine 1×1-Kernaufgabe.

## Stockwerke

| Stockwerk | Bereich | Freischaltung |
|---|---|---|
| Erdgeschoss | Grundlagen: 1×1 (Reihen, Geteilt, Lücken, Nullen, Zerlegen, Rechentricks, Prüfung) | offen |
| 1. Stock | Grundlagen: Begriffe und Rechenregeln (Lernziele 2a: Begriffe auswählen, anwenden und schreiben, Quadratzahlen bis 15², Potenzen, Umkehroperation, Punkt vor Strich, Klammern) | nach der Prüfung im Erdgeschoss |
| 2. Stock | Variablen 1 (Lernziele 2b: einsetzen, Term zum Text, Text zum Term, zwei Variablen) | nach der Prüfung im Stockwerk darunter oder mit Code |
| Zusatzraum | Freiwillig: Teiler und Teilbarkeit (Lernziele 2c: Teiler/Vielfache, Teilbarkeitsregeln 2–10, Primzahlen) | zusammen mit dem 2. Stock |
| Zusatzraum | Freiwillig: ggT, kgV, Primfaktoren | zusammen mit dem 2. Stock |
| 3. Stock | Grössen umrechnen (Lernziele 3b: Komma-Code bilden und Komma verschieben, Längen, Gewichte, Hohlmasse, Zeit, Vorsilben, gemischte Schreibweise, Dreisatz) | nach der Prüfung im Stockwerk darunter oder mit Code |
| Zusatzraum | Freiwillig: Prozente (einfache Prozente, Prozent und Brüche, Bruchteile) | zusammen mit dem 3. Stock |
| 4. Stock | Flächen und Volumen (Lernziele 3c: Komma-Code mit ² und ³, umrechnen, Volumen und Liter, Rechteck, Quader) | nach der Prüfung im Stockwerk darunter oder mit Code |
| 5. Stock | Ganze Zahlen (Lernziele 6a und 6c) | nach der Prüfung im Stockwerk darunter oder mit Code |
| 6. Stock | Überwachungsraum: Koordinaten (Lernziele 6b.2 und 6b.3) | nach der Prüfung im Stockwerk darunter oder mit Code |
| 7.–8. Stock | Brüche, Dezimalzahlen | nach der Prüfung im Stockwerk darunter oder mit Code (Tresore folgen) |

Dazu: Einstufung beim ersten Start, freiwilliges Aufwärmen (5 Aufgaben, Tagesbonus), Sterne, Ruf und Ränge, Goldbarren für Ausrüstung, Abzeichen, Blitzrunde, 1×1-Tafel mit Wartung.

## Lehrerbereich und Codes

Die Stockwerke sind auf Gebäude verteilt, und jedes Gebäude ist ein Auftrag der Firma: Zentrale, Bank, Lagerhaus, Museum und Juwelier. Auf der Karte wählt man das Gebäude oben aus, und die Stockwerke werden in jedem Gebäude ab dem Erdgeschoss gezählt. Öffnet sich ein neues Gebäude, erscheint «Neuer Auftrag». Pro abgeschlossenem Auftrag gibt es einen neuen Titel (Auszubildende/r, Junior-Prüfer/in, Bank-Prüfer/in …); der Ruf zählt daneben als Ruf-Stufe 1–8 und schaltet Ausrüstung frei.

Auf der Karte steht bei jedem Stockwerk das Kapitel im Lehrmittel (z.B. «Kapitel 2c»).

Jedes Stockwerk öffnet sich von selbst, sobald die Abschlussprüfung im Stockwerk darunter bestanden ist (Zusatzräume muss man dafür nicht machen). Mit einem Code kann die Lehrperson ein Stockwerk früher öffnen, zum Beispiel wenn jemand unten noch nicht fertig ist, die Klasse aber schon weiter ist.

Im Lehrerbereich (Link auf der Startseite) legt die Lehrperson einmal ein Passwort fest. Das Spiel zeigt dann eine Zeile `const CONFIG=…` mit Prüfsummen. Diese Zeile ersetzt die gleichnamige Zeile in `index.html`. Danach zeigt der Lehrerbereich alle Codes als Liste (Stockwerk, Kapitel, Code) zum Drucken. QR-Codes gibt es seit 19.12.2026 nicht mehr; früher verteilte QR-Links funktionieren weiterhin.

## Spielstand

Der Fortschritt liegt im Browser des Geräts (mehrere Profile pro Gerät). Mit «Spielstand speichern» lässt er sich als JSON-Datei sichern und auf einem anderen Gerät wieder laden.

## Neue Tresore

Alles steckt in `index.html`. Ein neuer Tresor ist ein Eintrag in der Liste `levels` eines Stockwerks in `AREAS` (siehe Kommentar im Code). Die `id` eines Tresors oder Stockwerks nie ändern, sonst gehen gespeicherte Sterne oder Freischaltungen verloren.
