# Scanner PWA – ein Versuchsprojekt zur KI-gestützten Softwareentwicklung

> **Kurzfassung**
>
> * **Was:** ein mobiler Dokumentenscanner, der komplett im Browser läuft. Foto eines Dokuments, automatisch eine flache, gut lesbare A4-Seite, Download als PDF. Bilder verlassen das Gerät nie.
> * **Warum:** Das Projekt ist ein Experiment. Es prüft, ob sich ein technisch anspruchsvolles Vorhaben mit KI-Coding-Agents strukturiert, nachvollziehbar und unter menschlicher Kontrolle umsetzen lässt.
> * **Wie:** nach einem eigenen, schrittweisen Vorgehen, der AI Prompt Library. Agents erarbeiten jeden Schritt als Pull Request; Fach- und Technikentscheidungen treffe ich selbst.

## Inhalt

1. [Warum dieses Projekt](#warum-dieses-projekt)
2. [Wie wir vorgehen](#wie-wir-vorgehen)
3. [Projektvision](#projektvision)
4. [Was aus der Vision abgeleitet wird](#was-aus-der-vision-abgeleitet-wird)

## Warum dieses Projekt

KI-Coding-Agents können in kurzer Zeit viel Code erzeugen. Offen ist, ob sie
auch ein komplexes Vorhaben verlässlich zu Ende bringen: mit klaren
Anforderungen, begründeter Architektur, Sicherheit, Tests und einem Ergebnis,
das ein Mensch nachvollziehen und verantworten kann.

Scanner PWA ist dafür ein bewusst anspruchsvoller Prüfstein. Kamera,
Bildverarbeitung, PDF-Erzeugung, Offline-Fähigkeit und Datenschutz müssen
vollständig im Browser zusammenspielen, ohne Server.

Ein erster Anlauf verfolgte dieselbe Projektvision klassisch iterativ mit
KI-Unterstützung, ausgehend vom Code statt von einer Spezifikation. Oft auch 
als [Vibe-Coding](https://de.wikipedia.org/wiki/Vibe-Coding) bezeichnet. Die
automatische Umwandlung eines Fotos in einen sauberen Scan erreichte dabei das
Ziel nicht. Dieser Stand ist im Branch
[`backup/opencv-stand-2026-10-14`](https://github.com/alexanderweigelt/ScannerPWA/tree/backup/opencv-stand-2026-10-14)
gesichert. Der Neustart prüft, ob ein strukturiertes, spezifikationsgetriebenes
Vorgehen mit Agents zu einem besseren Ergebnis führt.

## Wie wir vorgehen

Grundlage ist meine **AI Prompt Library**: ein generisches, projektunabhängiges
Vorgehen für Webprojekte mit KI-Agents in zehn aufeinander aufbauenden
Schritten (P01 bis P10). Jeder Schritt hat einen festen Auftrag, definierte
Eingaben und Ergebnisse sowie einen gemeinsamen Vertrag, der in allen Schritten
wortgleich ist.

Grob führt der Weg von der Vision zum Code so:

1. **Verstehen:** Anforderungen mit prüfbaren Akzeptanzkriterien, Gestaltung
2. **Entscheiden:** Architektur, Technik und Sicherheit
3. **Absichern:** Konsistenzprüfung über alle Dokumente, Spezifikations-Baseline
4. **Einrichten:** Projektbeschreibung, Anweisungen für Coding Agents, Werkzeuge
   und automatische Prüfungen
5. **Umsetzen:** Code und Tests gegen die Spezifikation

Dabei gelten ein paar feste Regeln:

* **Frische Sitzung je Schritt:** Ein Agent baut nur auf den Dateien im
  Repository auf, nicht auf einem Chatverlauf. Was nicht in Dateien steht,
  gilt nicht.
* **Ergebnis als Pull Request:** Kein Agent schreibt direkt auf `main`. Jeder
  Schritt endet als Pull Request, den ich prüfe und übernehme.
* **Der Mensch entscheidet:** Technik-, Architektur- und Sicherheitsfragen
  stellt der Agent als Auswahl mit wenigen Optionen, deren Folgen und einer
  Empfehlung. Entschieden wird nur durch mich; jede Entscheidung ist im
  Repository belegt.
* **Nachweise statt Behauptungen:** Prüfungen werden ausgeführt und mit
  Ergebnis festgehalten, inklusive absichtlich eingebauter Fehler, die eine
  Prüfung finden muss. Was nicht geprüft werden konnte, steht als Lücke da.
* **Die Methode wird mitgeprüft:** Ein Durchlaufprotokoll bewertet neben dem
  Projekt auch die Library selbst, etwa wie viel Eingabe sie vom Menschen
  verlangt und ob sie ehrlich abschließt.

## Projektvision

*Die Vision ist bewusst technikneutral formuliert und schreibt keine Frameworks
oder Bibliotheken vor.*

### Kern

Ein mobiler Dokumentenscanner, der vollständig im Browser läuft: Kamera öffnen,
Dokument fotografieren, automatisch als flache, gut lesbare A4-Seite aufbereiten
und als PDF herunterladen. Bilder verlassen das Gerät nie.

**Leitablauf:** Kamera starten → Aufnehmen → Verarbeiten → Vorschau → Seite
hinzufügen → PDF exportieren, mit möglichst wenig Reibung.

### Zielgruppe

Menschen, die unterwegs schnell ein Papierdokument digitalisieren wollen, ohne
eine native App zu installieren oder Daten in eine Cloud zu laden.

* **Primär:** Smartphone mit Rückkamera, Android und iOS
* **Sekundär:** Laptop oder Desktop mit Webcam
* **Datenschutz als Merkmal:** Kein Server sieht je ein Bild

### Nutzerablauf

1. Startbildschirm mit einer klaren Aktion; die Kamera startet nur auf Nutzeraktion.
2. Live-Vorschau im Hochformat, ohne Verzerrung, optional mit A4-Rahmen als Ausrichtungshilfe.
3. Aufnahme in voller Auflösung.
4. Verarbeitung: Dokument finden, Ecken bestimmen, perspektivisch entzerren, ins
   Hochformat bringen, kontrastreicher Schwarz-Weiß-Look.
5. Ergebnis-Vorschau mit „Übernehmen“ oder „Neu aufnehmen“. Wird kein Dokument
   erkannt, bleibt das Foto erhalten und es gibt eine verständliche Meldung.
6. Seiten sammeln: hinzufügen, löschen, umsortieren.
7. PDF-Export: A4 hoch, eine Seite pro Scan in der angezeigten Reihenfolge.

### Gestaltungsgrundsätze

* Mobile first, minimale Schritte zwischen Aufnahme und Download
* Kamerawahl automatisch: Rückkamera, dann Frontkamera, dann Webcam
* Durchgängig A4 hoch (210 × 297 mm), kein versehentliches Querformat
* Jeder Fehler ist wiederholbar, die App hängt nie
* Lesbarkeit vor Effekt
* Eindeutige App-Zustände (Start, Kamera aktiv, Scan-Vorschau, Seitenliste, Export)

### Rahmenbedingungen

| Bereich | Vorgabe |
| --- | --- |
| Hosting | Statische GitHub Page unter <https://alexanderweigelt.github.io/ScannerPWA/>, keine Serverkomponente |
| Verarbeitung | Bildverarbeitung und PDF-Erzeugung vollständig auf dem Gerät |
| PWA | Installierbar auf Smartphone und Desktop |
| Offline | Nach dem ersten Besuch ohne Netz voll nutzbar |
| Kamera | Nur nach Zustimmung, über HTTPS |
| Datenschutz | Kein Upload, Bilder bleiben im Arbeitsspeicher |
| Abhängigkeiten | Alle Laufzeit-Ressourcen werden mit der App ausgeliefert, nichts von Fremdservern |

### Qualitätsziele

* Referenzbilder: eines muss zuverlässig gelingen, eines muss sauber als Fehler
  erkannt werden; beide automatisiert geprüft
* Zwischenschritte der Bildverarbeitung lassen sich zur Fehlersuche sichtbar machen
* Automatisierte Prüfung des ganzen Ablaufs auf Desktop und im Smartphone-Format
* Kamerafunktionen zusätzlich auf echten Geräten geprüft
* Wiederholtes Scannen lässt den Speicherverbrauch nicht stetig wachsen

### Ausbaustufen

| Stufe | Umfang |
| --- | --- |
| 1 – Einzelseite | Kamera, Aufnahme, automatische Scan-Aufbereitung, Vorschau, einseitiges PDF, installierbar, offline |
| 2 – Mehrseitig | Seiten hinzufügen, löschen, umsortieren, ein PDF in richtiger Reihenfolge |
| 3 – Komfort | Zuschnitt manuell, A4 oder Letter, Qualität bzw. Dateigröße wählbar, Teilen-Menü, Sitzung lokal wiederherstellen |

## Was aus der Vision abgeleitet wird

Aus der Vision entsteht Schritt für Schritt eine Spezifikation im Repository.
Sie ist die verbindliche Grundlage für den Code, nicht umgekehrt.

| Dokument | Zweck |
| --- | --- |
| [REQUIREMENTS.md](https://github.com/alexanderweigelt/ScannerPWA/blob/main/REQUIREMENTS.md) und [docs/requirements/](https://github.com/alexanderweigelt/ScannerPWA/tree/main/docs/requirements) | Anforderungen je Ausbaustufe, jede als eigener Datensatz mit prüfbaren Akzeptanzkriterien (Given/When/Then) |
| [DESIGN.md](https://github.com/alexanderweigelt/ScannerPWA/blob/main/DESIGN.md) | Gestaltung: Design-Tokens, Komponenten, Ansichten, Zustände und Zugänglichkeitsziele |
| [ARCHITECTURE.md](https://github.com/alexanderweigelt/ScannerPWA/blob/main/ARCHITECTURE.md) | Architektur nach arc42 mit Diagrammen, Engineering-Regeln und Qualitäts-Gates |
| [docs/adr/](https://github.com/alexanderweigelt/ScannerPWA/tree/main/docs/adr) | Architekturentscheidungen mit Alternativen und Begründung |
| [SECURITY.md](https://github.com/alexanderweigelt/ScannerPWA/blob/main/SECURITY.md) | Bedrohungsmodell und Sicherheitsziele mit Bezug auf OWASP ASVS |
| [docs/clarifications.md](https://github.com/alexanderweigelt/ScannerPWA/blob/main/docs/clarifications.md) | Klärungsjournal: offene Fragen, Entscheidungen, Befunde und Durchlaufprotokoll |
| [docs/baseline-review.md](https://github.com/alexanderweigelt/ScannerPWA/blob/main/docs/baseline-review.md) | Prüfbericht zum festgeschriebenen Spezifikationsstand |

Weiche Formulierungen der Vision werden dabei in messbare Kriterien übersetzt.
„Gut lesbar“ etwa wird über die Genauigkeit der erkannten Ecken, das
Seitenverhältnis und einen Mindestkontrast prüfbar gemacht.
