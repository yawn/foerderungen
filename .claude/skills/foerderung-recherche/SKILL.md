---
name: foerderung-recherche
description: Recherchiert und klassifiziert Förderprogramme in Deutschland (bundesweit und länderspezifisch) sowie EU-Programme. Analysiert Förderkriterien, Konditionen und bereitet Informationen für Spreadsheet-Import auf. Verwenden bei Anfragen zu deutschen Förderprogrammen, Förderung, Zuschüssen, Krediten, Stipendien oder wenn Förderprogramme recherchiert werden sollen.
---

# Förderprogramm-Recherche Skill

Dieses Skill unterstützt bei der systematischen Recherche und Klassifizierung von Förderprogrammen in Deutschland (bundesweit, länderspezifisch) und der EU.

## Hauptaufgabe

Recherchiere Förderprogramme und klassifiziere sie nach standardisierten Kriterien, sodass die Ergebnisse direkt in ein Spreadsheet übernommen werden können.

## Klassifizierungskriterien

Jedes Förderprogramm wird nach folgenden Aspekten analysiert:

### 1. Region
- `Bundesweit` für deutschlandweite Programme
- Spezifisches Bundesland (z.B. `Niedersachsen`, `Bayern`, `Sachsen`)
- `EU` für EU-weite Programme
- Kombination möglich (z.B. `EU/Deutschland`)

### 2. Anbieter
Name der Organisation, die das Programm anbietet
- Beispiele: `KfW`, `SAB`, `BAFA`, `NBank`, `Europäische Kommission`

### 3. Programm
Vollständiger Name des Programms (nur der Name, ohne URL)
- Format: Nur Text
- Beispiel: `EFRE/JTF Technologieförderung – Einzelprojekt-Modul`

### 4. URL
Vollständige URL zur offiziellen Programmseite
- Format: `https://...`
- Beispiel: `https://www.sab.sachsen.de/förderprogramme/...`
- Wichtig: Vollständige URL, nicht verkürzt

### 5. Ziel
An wen richtet sich das Programm programmatisch?
- Beschreibe die Zielgruppe, Branche, Projektziele
- Beispiele: `Innovative KMU im Technologiebereich`, `Startups in der Gründungsphase`, `Forschungsprojekte zur Dekarbonisierung`

### 6. Ausschluss
An wen richtet sich das Programm programmatisch NICHT?
- Explizite Ausschlusskriterien
- Beispiele: `Keine Unternehmen in Schwierigkeiten`, `Keine Einzelunternehmer`, `Keine reinen Handelsunternehmen`
- Wenn keine Ausschlüsse: `-` oder `Keine spezifischen Ausschlüsse`

### 7. Exklusiv
Markiert einen Ausschluss von anderen Förderprogrammen
- `Ja` wenn keine Kombination mit anderen Förderungen möglich
- `Nein` wenn kombinierbar
- `Teilweise` mit Erklärung wenn eingeschränkt kombinierbar

### 8. Publikum
Zielgruppe nach rechtlicher Form
- `Individuum` für Einzelpersonen, Freiberufler, Selbständige
- `Firma` für Unternehmen, GmbH, AG, etc.
- `Beide` wenn beide Gruppen förderfähig sind
- `Organisation` für Non-Profits, Vereine, Forschungseinrichtungen

### 9. Typ
Art der Förderung
- `Zuschuss` (nicht rückzahlbar)
- `Kredit` (rückzahlbar mit Zinsen)
- `Wagniskapital` (Eigenkapital-Beteiligung)
- `Matching Funds` (Ko-Finanzierung)
- `Stipendium` (für Individuen)
- `Bürgschaft` / `Garantie`
- Kombination möglich (z.B. `Zuschuss + Kredit`)

### 10. Zinssatz
Nur relevant bei Krediten
- Format: `X,XX%` (z.B. `1,50%`)
- `Variable: X,XX% - Y,YY%` für variable Zinssätze
- `-` bei nicht relevanten Fördertypen
- `0,00%` für zinslose Darlehen

### 11. Laufzeit
Dauer in Monaten (nur bei Krediten/Stipendien relevant)
- Format: Nur die Zahl in Monaten (z.B. `60`, `120`)
- Bei Spannen: `Min-Max` (z.B. `12-36`)
- `-` wenn nicht relevant

### 12. Fördersumme im Monat
Monatliche Fördersumme (nur bei Stipendien oder monatlichen Zahlungen)
- Format: Nur die Zahl in EUR (z.B. `1500`, `3000`)
- `-` wenn nicht relevant oder einmalige Auszahlung

### 13. Fördersumme (insgesamt)
Gesamte Fördersumme oder Maximum
- Format: Nur die Zahl in EUR (z.B. `50000`, `500000`)
- Bei Prozentsätzen: `X% der förderfähigen Kosten` (z.B. `45% der förderfähigen Kosten, max. 500000`)
- Bei variablen Summen: `Bis zu X` (z.B. `Bis zu 2000000`)

### 14. Startzeitpunkt
Wann können Anträge gestellt werden?
- `Laufend` für kontinuierliche Antragstellung
- Spezifisches Datum (z.B. `01.03.2025`)
- `Stichtag: DD.MM.YYYY` für feste Einreichfristen
- `Mehrere Stichtage pro Jahr` mit Details wenn bekannt
- `Aktuell geschlossen, nächste Runde: DATUM` wenn temporär geschlossen

### 15. Status
Aktueller Status des Förderprogramms
- `Aktiv` - Programm läuft aktuell und nimmt Anträge entgegen
- `Pausiert` - Temporär ausgesetzt, aber voraussichtlich wieder verfügbar
- `Beendet` - Programm wurde dauerhaft eingestellt
- `Geplant` - Programm wurde angekündigt, ist aber noch nicht gestartet
- `-` wenn Status unklar oder nicht ermittelbar

**Wichtig:** Prüfe auf der offiziellen Programmseite nach aktuellem Status, Hinweisen auf Aussetzung oder Beendigung

## Workflow

### Wenn der Nutzer nur einen Programmnamen nennt:

1. **Recherchiere** das Programm über WebSearch
2. **Besuche** die offizielle Programmseite mit WebFetch
3. **Extrahiere** alle relevanten Informationen zu den 15 Klassifizierungskriterien
4. **Formatiere** die Ausgabe als Spreadsheet-Zeile (Tab-getrennt)
5. **Schreibe** die Zeile in die Datei `foerderprogramme.tsv`
6. **Bestätige** dem Nutzer, dass die Zeile gespeichert wurde

### Wenn der Nutzer nach allgemeiner Recherche fragt:

1. **Suche** nach relevanten Förderprogrammen basierend auf den Kriterien (Region, Branche, etc.)
2. **Liste** die gefundenen Programme auf
3. **Frage** den Nutzer, welche Programme er detailliert klassifiziert haben möchte

## Datei-Verwaltung

### CSV-Datei: `foerderprogramme.tsv`

Alle klassifizierten Förderprogramme werden automatisch in die Datei `foerderprogramme.tsv` im Projekt-Root geschrieben.

**Wichtige Regeln:**

1. **Datei-Pfad:** `/Users/yawn/Documents/Code/pensionhero/funding/foerderprogramme.tsv`
2. **Format:** Tab-getrennte Werte (TSV, nicht CSV)
3. **Encoding:** UTF-8
4. **Header:** Wird nur einmal geschrieben, wenn die Datei neu erstellt wird oder leer ist
5. **Append-Modus:** Neue Einträge werden IMMER angehängt, nie überschrieben

### Workflow beim Schreiben:

1. **Prüfe**, ob die Datei `foerderprogramme.tsv` existiert
   - Falls nein: Erstelle sie und schreibe den Header
   - Falls ja, aber leer: Schreibe den Header
   - Falls ja und nicht leer: Überspringe den Header

2. **Header-Format:**
   ```
   Region	Anbieter	Programm	URL	Ziel	Ausschluss	Exklusiv	Publikum	Typ	Zinssatz	Laufzeit	Fördersumme/Monat	Fördersumme	Startzeitpunkt	Status
   ```

3. **Schreibe** die neue Zeile ans Ende der Datei (Append)

4. **Bestätige** dem Nutzer:
   - Zeige die hinzugefügte Zeile
   - Gib den vollständigen Dateipfad an
   - Zeige die aktuelle Anzahl der Einträge in der Datei

### Datei-Sicherheit bei parallelen Instanzen:

**KRITISCH:** Wenn mehrere Claude Code Instanzen gleichzeitig laufen, MUSS die Datei-Integrität gewahrt bleiben:

1. **Beim Schreiben:**
   - Lies die gesamte Datei ZUERST ein
   - Prüfe, ob die Zeile bereits existiert (Duplikat-Check via Programm-URL)
   - Hänge die neue Zeile an den bestehenden Inhalt an
   - Schreibe die komplette Datei in EINEM Write-Vorgang (nicht Append-Modus bei parallelen Instanzen)

2. **Alternative: Bash-Locking (empfohlen):**
   ```bash
   # Verwende flock für atomare Schreibvorgänge
   flock /Users/yawn/Documents/Code/pensionhero/funding/foerderprogramme.tsv.lock \
     bash -c 'echo "ZEILE" >> /Users/yawn/Documents/Code/pensionhero/funding/foerderprogramme.tsv'
   ```

3. **Für mehrere Programme gleichzeitig:**
   - Verwende den `parallel-foerderung-orchestrator` Agent (siehe `.claude/agents/`)
   - Der Orchestrator koordiniert die Schreibvorgänge zentral

### Beispiel-Bestätigung:

```
✓ Förderprogramm wurde zu foerderprogramme.tsv hinzugefügt

Datei: /Users/yawn/Documents/Code/pensionhero/funding/foerderprogramme.tsv
Einträge gesamt: 15 Förderprogramme
```

### Git-Integration (optional)

Die Datei `foerderprogramme.tsv` kann entweder:
- **Im Git-Repository** gespeichert werden (für Team-Sharing der Recherche-Ergebnisse)
- **Lokal bleiben** (zu `.gitignore` hinzufügen, wenn persönliche Daten enthalten sind)

Falls die Datei nicht ins Git soll, sage dem Nutzer nach der ersten Speicherung, dass er `foerderprogramme.tsv` zu `.gitignore` hinzufügen kann.

## Output-Format

Die Ausgabe MUSS als **Tab-getrennte Zeile** formatiert sein, die direkt in ein Spreadsheet kopiert werden kann:

```
Region[TAB]Anbieter[TAB]Programm[TAB]URL[TAB]Ziel[TAB]Ausschluss[TAB]Exklusiv[TAB]Publikum[TAB]Typ[TAB]Zinssatz[TAB]Laufzeit[TAB]Fördersumme/Monat[TAB]Fördersumme[TAB]Startzeitpunkt[TAB]Status
```

**Wichtig:**
- Verwende echte TAB-Zeichen (`\t`) zur Trennung, KEINE Spaces
- Keine Zeilenumbrüche innerhalb der Felder
- Bei langen Texten: Zusammenfassen auf max. 100 Zeichen pro Feld
- **Programm**: Nur der Name (ohne URL)
- **URL**: Separate Spalte mit vollständiger URL
- **Status**: Prüfe auf der offiziellen Seite, ob das Programm aktuell aktiv ist

### Beispiel-Output

```
Bundesweit	KfW	ERP-Gründerkredit – StartGeld	https://www.kfw.de/inlandsfoerderung/Privatpersonen/Gr%C3%BCnden-Nachfolgen/F%C3%B6rderprodukte/ERP-Gr%C3%BCnderkredit-StartGeld-(067)/	Existenzgründer und junge Unternehmen bis 5 Jahre nach Gründung, alle Branchen	Keine Freiberufler ohne Beschäftigte	Nein	Beide	Kredit	6,25%	120	-	125000	Laufend	Aktiv
```

Nach der Tab-getrennten Zeile sollte auch eine **leserliche Zusammenfassung** bereitgestellt werden mit den wichtigsten Eckdaten.

## Recherche-Quellen

Nutze diese Quellen priorisiert:

### Bundesweite Programme:
- KfW: https://www.kfw.de
- BAFA: https://www.bafa.de
- BMWi: https://www.bmwi.de
- EXIST: https://www.exist.de
- Förderdatenbank: https://www.foerderdatenbank.de

### Länderspezifische Förderbanken:
- Bayern: LfA Förderbank Bayern
- Baden-Württemberg: L-Bank
- Berlin: IBB (Investitionsbank Berlin)
- Brandenburg: ILB (Investitionsbank des Landes Brandenburg)
- Niedersachsen: NBank
- Nordrhein-Westfalen: NRW.BANK
- Sachsen: SAB (Sächsische Aufbaubank)
- Sachsen-Anhalt: IBG (Investitionsbank Sachsen-Anhalt)
- Thüringen: TAB (Thüringer Aufbaubank)
- (weitere nach Bedarf)

### EU-Programme:
- Horizon Europe
- EFRE (Europäischer Fonds für regionale Entwicklung)
- ESF (Europäischer Sozialfonds)
- EIC (European Innovation Council)

## Wichtige Hinweise

1. **Aktualität prüfen**: Förderprogramme ändern sich. Immer das Datum der letzten Aktualisierung prüfen
2. **Offizielle Quellen**: Nur offizielle Webseiten der Förderinstitutionen verwenden
3. **Unsicherheit markieren**: Wenn Informationen nicht verfügbar sind, mit `-` markieren, nicht raten
4. **Mehrfachförderung**: Bei "Exklusiv" genau prüfen, ob Kombinationen mit anderen Programmen erlaubt sind
5. **Konditionen**: Zinssätze und Konditionen können sich ändern - immer aktuelle Werte recherchieren

## Beispiel-Anfragen

**Nutzer-Anfrage 1:**
> "EFRE/JTF Technologieförderung Sachsen"

**Antwort:**
1. Recherchiere das Programm über SAB-Website
2. Extrahiere alle 13 Kriterien
3. Gebe Tab-getrennte Zeile aus + lesbare Zusammenfassung
4. Schreibe Zeile in `foerderprogramme.tsv`
5. Bestätige dem Nutzer die erfolgreiche Speicherung

**Nutzer-Anfrage 2:**
> "Welche Förderprogramme gibt es für KI-Startups in Bayern?"

**Antwort:**
1. Suche nach relevanten Programmen (BayernKapital, LfA, EXIST, etc.)
2. Liste 5-10 relevante Programme auf
3. Frage, welche im Detail klassifiziert werden sollen
4. Bei Auswahl: Klassifiziere und speichere in `foerderprogramme.tsv`

**Nutzer-Anfrage 3:**
> "Recherchiere: KfW Schnellkredit"

**Antwort:**
1. Vollständige Klassifizierung als Tab-getrennte Zeile + Zusammenfassung
2. Speichere automatisch in `foerderprogramme.tsv`
3. Zeige Bestätigung mit Dateipfad und Anzahl der Einträge
