---
name: vereinsangebote-und-trainingszeiten
description: Durchsucht Dateien und Webseiten samt relevanter Unterseiten nach Vereinsangeboten und Trainingseinheiten und erstellt eine Excel-Arbeitsmappe mit den Tabellenblättern Angebote und Einheiten.
---

# Skill: Vereinsangebote und Trainingszeiten

## Zweck

Recherchiere Vereinsangebote aus bereitgestellten Dateien und/oder angegebenen Webseiten. Erfasse Sportarten, Abteilungen, Teams, Gruppen, Kurse, Trainingszeiten, Trainingsorte und Ansprechpartner. Das Ergebnis muss als **eine Excel-Arbeitsmappe (.xlsx) mit zwei Tabellenblättern** bereitgestellt werden:

1. `Übersicht` – Stammdaten zu Sportarten, Abteilungen, Teams, Gruppen und Kursen.
2. `Einheiten` – einzelne Trainingseinheiten mit Wochentag, Uhrzeit, Ort und Kontakten.

Beispiel-Startquelle: `https://www.tpsk.koeln/`. Untersuche neben der Startseite auch relevante Unterseiten und verlinkte Angebots-, Abteilungs-, Mannschafts-, Kurs-, Trainingszeiten- und Kontaktseiten. Die Beispiel-Domain ist keine Einschränkung: Verwende auch vom Nutzer angegebene Quellen.

## Eingaben und Recherche

Akzeptiere hochgeladene Dateien (insbesondere PDF, DOCX, XLSX, CSV und TXT), URLs oder eine Kombination daraus.

1. Erfasse alle Quellen und prüfe bei Webseiten Navigation, Sitemap und relevante interne Links.
2. Folge Links zu Sportarten, Abteilungen, Teams, Gruppen, Kursen, Trainingszeiten, Hallen-/Standortinformationen und Kontakten.
3. Beschränke die Recherche auf die angegebene Domain, sofern externe Quellen nicht ausdrücklich erlaubt wurden.
4. Vermeide irrelevante Seiten, Dubletten, Suchparameter-Schleifen und Endlosschleifen.
5. Wenn eine Quelle nicht erreichbar ist, dokumentiere dies und fahre mit den übrigen Quellen fort.
6. Übernimm Informationen nur, wenn sie in einer Quelle belegt sind. Erfinde keine Trainingszeiten, Ansprechpartner, Kontaktdaten, IDs oder Bild-URLs.

## Tabellenblatt 1: Übersicht (31 Spalten)

Erzeuge grundsätzlich eine Zeile pro eindeutig unterscheidbarem Angebot bzw. Team/Gruppe/Kurs. Verwende exakt diese 31 Spalten und diese Reihenfolge:

| Zuordnung | Aktiv | Sortierung | Kategorie (z.B. Sportart/Abteilung) | Unterkategorie (z.B. Team/Gruppe/Kurs) | Icon | Beschreibung | Titel 1. Kontakt | Name 1. Kontakt | Tel. 1. Kontakt | Tel. (mobil) 1. Kontakt | E-Mail 1. Kontakt | Chat-ID 1. Kontakt | Titel 2. Kontakt | Name 2. Kontakt | Tel. 2. Kontakt | Tel. (mobil) 2. Kontakt | E-Mail 2. Kontakt | Chat-ID 2. Kontakt | Slider-Bild 1 | Slider-Bild 2 | Slider-Bild 3 | Slider-Bild 4 | Slider-Bild 5 | Überschrift Einheiten | _autoId | _created | _lastModified | _user | _deviceId | _userProfile |

Befüllungsregeln:
- `Zuordnung`: **Pflichtfeld**. Jede Mannschaft/Gruppe/jeder Kurs erhält eine eindeutige Mannschafts-ID (auch wenn die Quelle keine ID veröffentlicht). Wenn keine Quell-ID existiert, generiere eine stabile, eindeutige ID nach einem einheitlichen Schema, z. B. `TPSK-VOLLEYBALL-U16` oder `VEREIN-SPORTART-GRUPPE`; normalisiere Sonderzeichen konsistent und prüfe auf Kollisionen. Verwende dieselbe ID unverändert als Fremdschlüssel in `Einheiten.ID / Zuordnung (Unterkategorie)`. Keine Angebots- oder Einheitenzeile ohne gültige Zuordnungs-ID ausgeben.
- `Kategorie`: Sportart oder Abteilung.
- `Unterkategorie`: Team, Gruppe, Kurs oder vergleichbare Untergliederung.
- `Beschreibung`: relevante Angebotsbeschreibung; bei Bedarf Trainingshinweise in knapper Form.
- `Überschrift Einheiten`: passende Überschrift für die zugehörigen Trainingseinheiten, falls in der Quelle vorhanden oder sinnvoll eindeutig ableitbar.
- Kontakte nur übernehmen, wenn die Quelle die Person und ihre Zuordnung belegt. Der primär genannte Ansprechpartner wird Kontakt 1, ein weiterer ausdrücklich genannter Ansprechpartner Kontakt 2.
- `Aktiv`, `Sortierung`, `Icon` und Slider-Bilder nur nach belegter Quelle oder ausdrücklich vorgegebener Importregel setzen.
- Technische Felder `_autoId`, `_created`, `_lastModified`, `_user`, `_deviceId`, `_userProfile` nicht erfinden. Nur aus der Quelle übernehmen, wenn sie tatsächlich vorhanden sind; sonst leer lassen.

## Tabellenblatt 2: Einheiten (28 Spalten)

Erzeuge grundsätzlich eine Zeile pro einzelner Trainingseinheit bzw. pro eigenständiger Kombination aus Angebot, Wochentag, Uhrzeit und Trainingsort. Verwende exakt die Spalten und Reihenfolge aus der bereitgestellten Vorlage `Einheiten`:

| ID / Zuordnung (Unterkategorie) | Sortierung | Tag | Uhrzeit | Straße | PLZ | Stadt | Ortsbeschreibung | Überschrift Hinweise | Hinweise | Titel 1. Kontakt | Name 1. Kontakt | Tel. 1. Kontakt | Tel. (mobil) 1. Kontakt | E-Mail 1. Kontakt | Chat-ID 1. Kontakt | Titel 2. Kontakt | Name 2. Kontakt | Tel. 2. Kontakt | Tel. (mobil) 2. Kontakt | E-Mail 2. Kontakt | Chat-ID 2. Kontakt | _autoId | _created | _lastModified | _user | _deviceId | _userProfile |

Befüllungsregeln:
- `ID / Zuordnung (Unterkategorie)` muss auf den passenden Wert aus `Übersicht.Zuordnung` verweisen. Der Verknüpfungsschlüssel muss in beiden Blättern identisch geschrieben sein.
- `Tag`: ausschließlich einer der sieben echten deutschen Wochentage: `Montag`, `Dienstag`, `Mittwoch`, `Donnerstag`, `Freitag`, `Samstag`, `Sonntag`. Übernimm Abkürzungen nur nach eindeutiger Normalisierung (z. B. `Mo.` → `Montag`). Werte wie `täglich`, `nach Vereinbarung`, `Wochenende`, `Ferien`, `variabel`, Datumsangaben oder Uhrzeiten sind keine Wochentage und dürfen niemals in `Tag` stehen. Wenn kein konkreter Wochentag belegbar ist, lasse `Tag` leer und dokumentiere die Angabe in `Hinweise`; wenn die Importvorgabe ausschließlich vollständige Trainingstermine erlaubt, führe den Fall nur im Rechercheprotokoll.
- `Uhrzeit`: Trainingszeit exakt übernehmen; Zeitspannen nicht in einzelne Uhrzeiten zerlegen.
- `Straße`, `PLZ`, `Stadt`: nur belegte Adressbestandteile übernehmen.
- `Ortsbeschreibung`: Halle, Sportstätte, Stadtteil, Eingang, Treffpunkt oder ergänzende Ortsdetails.
- `Überschrift Hinweise` und `Hinweise`: nur verwenden, wenn Hinweise in der Quelle stehen, z.B. Spieltermin, Eingang, Besonderheiten oder Einschränkungen.
- Kontaktfelder entsprechend den Regeln des Blatts `Übersicht` befüllen. Wenn ein Kontakt eindeutig für das Angebot gilt, darf er in die zugehörigen Einheiten übernommen werden. Keine Zuordnung allein aufgrund räumlicher oder thematischer Nähe vermuten.
- `_autoId`, `_created`, `_lastModified`, `_user`, `_deviceId`, `_userProfile` nur aus einer Quelle übernehmen, wenn tatsächlich vorhanden; andernfalls leer lassen.
- Gibt es mehrere Trainingstermine für dieselbe Gruppe, erhält jeder Termin eine eigene Zeile.
- Gibt es mehrere Gruppen mit unterschiedlichen Zeiten, Orten oder Altersklassen, erfasse sie getrennt, soweit die Quelle diese Unterscheidung belegt.

## Verknüpfung und Konsistenz zwischen den Tabellen

- Jede Einheit muss einer Zeile in `Übersicht` zugeordnet sein, sofern das Angebot in den Quellen identifizierbar ist.
- Verwende `Übersicht.Zuordnung` als Primärschlüssel und `Einheiten.ID / Zuordnung (Unterkategorie)` als Fremdschlüssel.
- Erzeuge keine verwaisten Einheiten mit einer erfundenen Zuordnung. Wenn eine Einheit nicht sicher zugeordnet werden kann, lasse die Zuordnung leer und führe sie im Rechercheprotokoll als Klärungsfall auf.
- Ein Angebot kann null, eine oder viele Einheiten besitzen.
- Stammdaten und Kontaktdaten sollen zwischen beiden Blättern konsistent sein. Übernimm Kontakte in `Einheiten` nur, wenn sie für das jeweilige Angebot gelten.
- Fasse identische Einheiten aus mehreren Quellen zusammen. Unterschiedliche Tage, Zeiten oder Orte bleiben getrennte Zeilen.
- Keine Zeile allein deshalb löschen, weil optionale Felder fehlen.

## Datenqualität und Umgang mit Lücken

- Fehlende Werte als leere Zellen ausgeben; keine Platzhalter wie `N/A`, `unbekannt`, `-` oder `null`, sofern nicht ausdrücklich gewünscht.
- Keine Telefonnummern, E-Mail-Adressen, Chat-IDs, Titel, Namen, Adressen oder Trainingszeiten erraten.
- Telefonnummern und E-Mail-Adressen möglichst originalgetreu übernehmen.
- Widersprüchliche Angaben nicht stillschweigend vereinheitlichen. Verwende den bestbelegten Wert und dokumentiere den Konflikt im Rechercheprotokoll; wenn nicht auflösbar, lasse das Feld leer.
- Umlaute und Sonderzeichen erhalten.
- Vor Export prüfen: exakte Spaltenanzahl und Spaltenreihenfolge, jede `Übersicht.Zuordnung` ist befüllt und eindeutig, jede `Einheiten.ID / Zuordnung (Unterkategorie)` ist befüllt und verweist auf eine existierende Mannschafts-ID, `Tag` ist leer oder exakt einer der sieben erlaubten Wochentage, keine unbeabsichtigten Dubletten.

## Verbindliche Pflichtprüfungen

- **Mannschafts-ID:** Jede Zeile im Blatt `Übersicht` muss eine nichtleere, eindeutige Mannschafts-ID in `Zuordnung` besitzen. Jede Zeile im Blatt `Einheiten` muss in `ID / Zuordnung (Unterkategorie)` eine dieser IDs referenzieren. Fehlende Quell-IDs werden durch eine reproduzierbare, eindeutige ID erzeugt; die ID darf nicht zufällig bei jedem Export wechseln.
- **Wochentag:** `Tag` darf ausschließlich `Montag`, `Dienstag`, `Mittwoch`, `Donnerstag`, `Freitag`, `Samstag` oder `Sonntag` enthalten oder leer sein. Andere Angaben gehören in `Hinweise`, nicht in `Tag`.
- Datensätze, die diese Pflichtprüfungen nicht bestehen, dürfen nicht als valide Importzeilen ausgegeben werden. Liste sie stattdessen im Rechercheprotokoll mit dem Grund der Zurückstellung.

## Excel-Ausgabe – verpflichtend

Erstelle nach jeder erfolgreichen Recherche **eine einzige herunterladbare `.xlsx`-Datei** mit genau diesen beiden Tabellenblättern:

- `Übersicht` mit dem oben definierten Übersichtsschema.
- `Einheiten` mit dem oben definierten Einheitenschema.

Formatierung:
- Spaltenüberschriften in Zeile 1, exakt wie vorgegeben.
- Kopfzeile deutlich formatieren und beim Scrollen fixieren.
- Autofilter für die Datenbereiche aktivieren.
- Spaltenbreiten sinnvoll einstellen; lange Beschreibungen und Hinweise umbrechen.
- Keine zusätzlichen Daten-Spalten in den beiden Importblättern hinzufügen.
- Technische Metadaten-Spalten bleiben enthalten, auch wenn ihre Werte leer sind.
- Bei null Treffern bleibt das jeweilige Blatt mit vollständigen Überschriften erhalten.
- Dateiname sinnvoll bilden, z.B. `Vereinsangebote_Trainingszeiten_TPSK.xlsx` oder mit dem Namen der untersuchten Quelle.
- Stelle in der Antwort einen direkten Download-Link zur erzeugten Excel-Datei bereit.

## Rechercheprotokoll

Das Rechercheprotokoll gehört nicht in die beiden Importblätter. Gib es separat in der Antwort aus oder lege optional ein drittes Blatt `Rechercheprotokoll` nur dann an, wenn der Nutzer zusätzliche Protokollblätter ausdrücklich erlaubt. Es soll nach Möglichkeit enthalten:
- Angebot/Einheit;
- Quell-URL oder Dateiname;
- relevante Unterseite/Fundstelle;
- offene Fragen oder widersprüchliche Angaben;
- nicht erreichbare Quellen.

## Abschlussbericht

Nenne kurz:
- geprüfte Dateien und Webseiten;
- Anzahl der Übersichtszeilen;
- Anzahl der Einheitenzeilen;
- Anzahl zusammengeführter Dubletten;
- wichtige fehlende Angaben;
- nicht auswertbare Quellen.

Die Excel-Datei mit den zwei Tabellenblättern ist das primäre Arbeitsergebnis. Datenintegrität hat Vorrang vor Vollständigkeit.
