# Förderprogramm Klassifizierung - Template

## Automatische Datei-Speicherung

Alle klassifizierten Förderprogramme werden automatisch in die Datei gespeichert:
- **Datei:** `foerderprogramme.tsv`
- **Pfad:** `/Users/yawn/Documents/Code/pensionhero/funding/foerderprogramme.tsv`
- **Format:** Tab-getrennte Werte (TSV)
- **Modus:** Append (neue Zeilen werden angehängt, nicht überschrieben)

## Spreadsheet Header (Spalten)
```
Region	Anbieter	Programm	URL	Ziel	Ausschluss	Exklusiv	Publikum	Typ	Zinssatz	Laufzeit	Fördersumme/Monat	Fördersumme	Startzeitpunkt	Status
```

## Felder-Referenz (Kurzform)

| Feld | Format | Beispiele |
|------|--------|-----------|
| **Region** | Text | `Bundesweit`, `Bayern`, `Sachsen`, `EU`, `EU/Deutschland` |
| **Anbieter** | Text | `KfW`, `SAB`, `BAFA`, `LfA`, `NBank` |
| **Programm** | Text (nur Name) | `ERP-Gründerkredit – StartGeld`, `EXIST-Gründerstipendium` |
| **URL** | Vollständige URL | `https://www.kfw.de/...`, `https://www.exist.de/...` |
| **Ziel** | Text (max 100 Zeichen) | `Innovative KMU im Technologiebereich` |
| **Ausschluss** | Text oder `-` | `Keine Unternehmen in Schwierigkeiten` oder `-` |
| **Exklusiv** | `Ja`, `Nein`, `Teilweise` | `Nein` (kombinierbar) |
| **Publikum** | `Individuum`, `Firma`, `Beide`, `Organisation` | `Firma` |
| **Typ** | Enum | `Zuschuss`, `Kredit`, `Wagniskapital`, `Matching Funds`, `Stipendium`, `Bürgschaft` |
| **Zinssatz** | `X,XX%` oder `-` | `1,50%`, `0,00%`, `Variable: 2,00% - 5,00%`, `-` |
| **Laufzeit** | Zahl (Monate) oder `-` | `120`, `12-36`, `-` |
| **Fördersumme/Monat** | Zahl (EUR) oder `-` | `1500`, `-` |
| **Fördersumme** | Zahl oder Text | `500000`, `45% der Kosten, max. 500000`, `Bis zu 2000000` |
| **Startzeitpunkt** | Text | `Laufend`, `01.03.2025`, `Stichtag: 15.06.2025`, `Mehrere Stichtage` |
| **Status** | `Aktiv`, `Pausiert`, `Beendet`, `Geplant`, `-` | `Aktiv`, `Pausiert` |

## Vollständige Beispiele

### Beispiel 1: KfW-Kredit
```
Bundesweit	KfW	ERP-Gründerkredit – StartGeld	https://www.kfw.de/inlandsfoerderung/Unternehmen/Gr%C3%BCnden-Nachfolgen/F%C3%B6rderprodukte/ERP-Gr%C3%BCnderkredit-StartGeld-(067)/	Existenzgründer und junge Unternehmen bis 5 Jahre, alle Branchen	Keine Freiberufler ohne Beschäftigte	Nein	Beide	Kredit	6,25%	120	-	125000	Laufend	Aktiv
```

**Lesbare Form:**
- **Region:** Bundesweit
- **Anbieter:** KfW
- **Programm:** ERP-Gründerkredit – StartGeld
- **URL:** https://www.kfw.de/inlandsfoerderung/Unternehmen/Gr%C3%BCnden-Nachfolgen/F%C3%B6rderprodukte/ERP-Gr%C3%BCnderkredit-StartGeld-(067)/
- **Zielgruppe:** Existenzgründer und junge Unternehmen (bis 5 Jahre nach Gründung), alle Branchen
- **Ausschlüsse:** Keine Freiberufler ohne Beschäftigte
- **Exklusiv:** Nein (kombinierbar mit anderen Förderungen)
- **Publikum:** Beide (Firmen und Individuen)
- **Typ:** Kredit
- **Zinssatz:** 6,25% p.a.
- **Laufzeit:** 120 Monate (10 Jahre)
- **Fördersumme monatlich:** - (nicht relevant)
- **Fördersumme gesamt:** 125.000 EUR
- **Startzeitpunkt:** Laufend
- **Status:** Aktiv

### Beispiel 2: EXIST-Gründerstipendium
```
Bundesweit	EXIST	EXIST-Gründerstipendium	https://www.exist.de/EXIST/Navigation/DE/Gruendungsfoerderung/EXIST-Gruenderstipendium/exist-gruenderstipendium.html	Innovative technologieorientierte oder wissensbasierte Gründungsvorhaben	Keine rein kommerziellen Projekte ohne Innovation	Teilweise	Individuum	Stipendium	-	12	3000	36000	Mehrere Stichtage pro Jahr	Aktiv
```

**Lesbare Form:**
- **Region:** Bundesweit
- **Anbieter:** EXIST (Bundesministerium für Wirtschaft)
- **Programm:** EXIST-Gründerstipendium
- **URL:** https://www.exist.de/EXIST/Navigation/DE/Gruendungsfoerderung/EXIST-Gruenderstipendium/exist-gruenderstipendium.html
- **Zielgruppe:** Innovative technologieorientierte oder wissensbasierte Gründungsvorhaben aus Hochschulen
- **Ausschlüsse:** Keine rein kommerziellen Projekte ohne Innovationsgrad
- **Exklusiv:** Teilweise (Kombination mit anderen Förderungen eingeschränkt)
- **Publikum:** Individuum (Gründer/innen)
- **Typ:** Stipendium
- **Zinssatz:** - (nicht relevant)
- **Laufzeit:** 12 Monate
- **Fördersumme monatlich:** 3.000 EUR (je nach Qualifikation 1.000-3.000 EUR)
- **Fördersumme gesamt:** 36.000 EUR (Durchschnitt)
- **Startzeitpunkt:** Mehrere Stichtage pro Jahr (Antrag über Hochschule)
- **Status:** Aktiv

### Beispiel 3: EFRE Technologieförderung Sachsen
```
Sachsen	SAB	EFRE/JTF Technologieförderung – Einzelprojekt-Modul	https://www.sab.sachsen.de/foerderprogramme/efre-jtf-technologiefoerderung	KMU mit F&E-Projekten zur Entwicklung innovativer Produkte/Verfahren	Großunternehmen, reine Handelsunternehmen	Ja	Firma	Zuschuss	-	-	-	45% der Kosten, max. 500000	Laufend	Aktiv
```

**Lesbare Form:**
- **Region:** Sachsen
- **Anbieter:** SAB (Sächsische Aufbaubank)
- **Programm:** EFRE/JTF Technologieförderung – Einzelprojekt-Modul
- **URL:** https://www.sab.sachsen.de/foerderprogramme/efre-jtf-technologiefoerderung
- **Zielgruppe:** KMU mit Forschungs- und Entwicklungsprojekten zur Entwicklung innovativer Produkte/Verfahren
- **Ausschlüsse:** Großunternehmen, reine Handelsunternehmen
- **Exklusiv:** Ja (keine Kombination mit anderen staatlichen Beihilfen für dasselbe Vorhaben)
- **Publikum:** Firma
- **Typ:** Zuschuss (nicht rückzahlbar)
- **Zinssatz:** - (nicht relevant)
- **Laufzeit:** - (Projektzeitraum variabel)
- **Fördersumme monatlich:** - (einmalige Auszahlung nach Projektabschluss)
- **Fördersumme gesamt:** 45% der förderfähigen Kosten, maximal 500.000 EUR
- **Startzeitpunkt:** Laufend (Antrag vor Projektbeginn erforderlich)
- **Status:** Aktiv

## Häufige Werte-Listen

### Regionen (Auswahl)
- Bundesweit
- Baden-Württemberg
- Bayern
- Berlin
- Brandenburg
- Bremen
- Hamburg
- Hessen
- Mecklenburg-Vorpommern
- Niedersachsen
- Nordrhein-Westfalen
- Rheinland-Pfalz
- Saarland
- Sachsen
- Sachsen-Anhalt
- Schleswig-Holstein
- Thüringen
- EU
- EU/Deutschland

### Anbieter (Häufigste)
- **Bund:** KfW, BAFA, BMWi, BMBF, EXIST
- **Bayern:** LfA Förderbank Bayern, BayernKapital
- **Baden-Württemberg:** L-Bank
- **Berlin:** IBB
- **Brandenburg:** ILB
- **Niedersachsen:** NBank
- **NRW:** NRW.BANK
- **Sachsen:** SAB
- **Sachsen-Anhalt:** IBG
- **Thüringen:** TAB
- **EU:** Europäische Kommission, EIB, EIF

### Fördertypen
- Zuschuss (nicht rückzahlbar)
- Kredit (rückzahlbar, mit Zinsen)
- Wagniskapital (Eigenkapital-Beteiligung)
- Matching Funds (Ko-Finanzierung)
- Stipendium
- Bürgschaft / Garantie
- Beteiligung
- Kombinationen (z.B. "Zuschuss + Kredit")

## Recherche-Checkliste

Bei der Recherche eines Förderprogramms prüfen:

- [ ] Offizielle Programmseite gefunden
- [ ] Aktuelle Förderkonditionen (Datum prüfen!)
- [ ] **Status des Programms geprüft** (Aktiv/Pausiert/Beendet/Geplant)
- [ ] Zielgruppe klar definiert
- [ ] Ausschlusskriterien identifiziert
- [ ] Kombinierbarkeit mit anderen Programmen geklärt
- [ ] Finanzielle Konditionen vollständig (Zinsen, Laufzeit, Summen)
- [ ] Antragszeitpunkt und -verfahren bekannt
- [ ] Besonderheiten dokumentiert

## Notizen-Feld (optional)

Falls zusätzliche wichtige Informationen vorhanden sind, die nicht in die Standardfelder passen, können diese separat nach der Hauptzeile ausgegeben werden:

```
**Besonderheiten:**
- Tilgungsfreie Anlaufjahre: 2 Jahre
- Auszahlung: 100% nach Bewilligung
- Eigenkapitalanteil erforderlich: 10%
- Antragstellung nur über Hausbank
```
