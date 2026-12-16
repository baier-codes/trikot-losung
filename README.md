# Trikotnummern-Losung

Ein kleines Web-Tool, mit dem wir in meiner Volleyballmannschaft die Trikotnummern für rund 36 Spielerinnen fair vergeben. Es läuft komplett im Browser, ohne Installation, ohne Server und ohne Anmeldung.

**Live-Demo:** https://[DEINNAME](https://baier-codes.github.io/trikot-losung/).github.io/trikot-losung/

## Das Problem

Für neue Trikots durften sich alle Spielerinnen ihre Nummer aussuchen. Beliebte Nummern wie 7, 10 oder 11 wollen aber viele. Gesucht war ein Verfahren, das

- fair ist und von allen akzeptiert wird,
- ohne lange Diskussionen auskommt,
- auch funktioniert, wenn nicht alle beim Losen da sind.

## Die Lösung

Der Ablauf besteht aus drei Teilen:

1. **Wünsche sammeln:** Alle geben per Google-Formular fünf Wunschnummern an, sortiert nach Priorität. Die Antworten landen in einer Google-Tabelle.
2. **Losen:** Die Antworten werden in diese Seite kopiert. Die Reihenfolge wird ausgelost, entweder per Zufallsgenerator oder analog mit Zetteln. Wer an der Reihe ist, bekommt ihren höchsten noch freien Wunsch.
3. **Ergebnis übernehmen:** Das Ergebnis wird zurück in die Tabelle kopiert. Dort werden Größen, Namen für den Aufdruck und die Selbstbeteiligung für die Bestellung erfasst.

### Warum dieses Verfahren fair ist

Das Verfahren heißt in der Spieltheorie *Random Serial Dictatorship*. Es hat eine wichtige Eigenschaft: **Taktieren lohnt sich nicht.** Jede Spielerin fährt am besten, wenn sie ihre echten Wünsche ehrlich angibt. Bei Alternativen wie „Wer allein eine Nummer will, bekommt sie sofort, sonst wird gelost“ könnte man durch geschicktes Angeben einen Vorteil bekommen.

Bevor wir uns entschieden haben, habe ich mit einer kleinen Simulation abgeschätzt, wie oft bei 30 bis 40 Spielerinnen alle fünf Wünsche schon vergeben sind. Im Schnitt trifft das etwa eine Spielerin. Für diesen Fall gibt es die Option „Später wählen“: Die Spielerin sucht sich nach der Ziehung eine der freien Nummern aus.

## Funktionen

- Einfügen der Antworten direkt aus Google Sheets. Zeitstempel und Kopfzeile werden erkannt und übersprungen.
- Prüfung vor dem Losen: doppelte Namen, doppelte Wunschnummern, Nummern außerhalb des erlaubten Bereichs, gesperrte Nummern
- Zwei Losverfahren: Zufall per `crypto.getRandomValues()` oder Eingabe einer analog gezogenen Reihenfolge
- Schrittweises Aufdecken mit großer Trikot-Anzeige, gut geeignet zum Zeigen auf einem Bildschirm im Training
- Sonderfall „alle Wünsche vergeben“: Die Nummer wird direkt nachgefragt, oder die Spielerin wählt später.
- Ergebnisliste zum Kopieren für die weitere Bearbeitung in der Tabelle
- Responsives Layout für Handy, Tablet und Laptop, mit hellem und dunklem Modus

## Technik

- Eine einzige Datei `index.html` mit HTML, CSS und JavaScript, ohne Frameworks und ohne Build-Schritt
- Gehostet über GitHub Pages
- Zufall über die Web Crypto API statt `Math.random()`
- Eingaben werden mit `localStorage` nur im eigenen Browser zwischengespeichert.
- Benutzereingaben werden vor der Anzeige escaped, damit kein eingefügter Text als HTML ausgeführt wird.

## Datenschutz

In diesem Repository stehen keine echten Daten, nur erfundene Beispielnamen. Die echten Wünsche liegen in einer privaten Google-Tabelle und werden erst beim Losen in die Seite eingefügt. Die Seite schickt nichts an einen Server: Alles bleibt im Browser des Geräts, auf dem gelost wird. Nach der Losung wird das Eingabefeld geleert.

## Benutzung

1. Die Seite öffnen.
2. Die Antworten aus der Tabelle kopieren und einfügen. Alternativ von Hand, eine Zeile pro Person: `Name; Wunsch 1; Wunsch 2; Wunsch 3; Wunsch 4; Wunsch 5`
3. „Losung starten“ oder „Mit Zetteln losen“ wählen.
4. Mit „Nächste ziehen“ Platz für Platz aufdecken.
5. Mit „Liste kopieren“ das Ergebnis übernehmen.

Zum Ausprobieren sind Beispieldaten vorausgefüllt.

## Entstehung

Idee, Anforderungen, Ablauf, Tests und den Einsatz im Verein habe ich übernommen. Den Code habe ich mit Unterstützung eines KI-Assistenten (Claude) erstellt und über mehrere Runden an unsere Anforderungen angepasst. Dazu gehören fünf statt drei Wünsche, die Option „Später wählen“ und die analoge Zettel-Ziehung.

## Mögliche Erweiterungen

- Direkter Import einer CSV-Datei statt Kopieren und Einfügen
- Export des Ergebnisses als Datei
- Speicherung einer laufenden Ziehung, damit ein Neuladen der Seite nichts zurücksetzt
- Automatisierte Tests für die Vergabelogik
