---
description: Durchsucht bereitgestellte Dateien und angegebene Webseiten
  samt relevanter Unterseiten nach Vereinsangeboten, Trainingszeiten,
  Gruppen und Kontakten und exportiert die Ergebnisse in ein festes
  Tabellenschema.
name: vereinsangebote-und-trainingszeiten
---

# Skill: Vereinsangebote und Trainingszeiten recherchieren

## Zweck

Recherchiere Vereinsangebote aus bereitgestellten Dateien und/oder
ausdrücklich angegebenen Webseiten. Erfasse Sportarten, Abteilungen,
Teams, Gruppen, Kurse, Trainingsinformationen und Ansprechpartner. Gib
die Ergebnisse als strukturierte Tabelle mit dem unten festgelegten
Spaltenschema aus.

Beispiel-Startquelle: `https://www.tpsk.koeln/`. Untersuche neben der
Startseite auch relevante Unterseiten und verlinkte Angebots-,
Abteilungs-, Mannschafts-, Kurs-, Trainingszeiten- und Kontaktseiten.
Die Beispiel-Domain ist keine Einschränkung: Verwende die vom Nutzer
angegebenen Quellen.

## Eingaben

Akzeptiere eine oder mehrere dieser Eingaben:

-   hochgeladene Dateien (PDF, DOCX, XLSX, CSV, TXT und vergleichbare
    lesbare Formate);
-   eine oder mehrere Webseiten-URLs;
-   eine Kombination aus Dateien und URLs;
-   optionale Vorgaben wie gewünschte Abteilungen, Altersgruppen,
    Standorte oder eine Begrenzung der zu durchsuchenden Seiten.

Wenn eine URL nicht erreichbar ist, melde dies und fahre mit den übrigen
Quellen fort. Frage nur nach, wenn ohne die fehlende Information keine
sinnvolle Recherche möglich ist.

## Rechercheablauf

1.  **Quelleninventar erstellen**
    -   Erfasse alle bereitgestellten Dateien und Start-URLs.
    -   Bei Webseiten: prüfe Navigation, Sitemap, interne Links und
        relevante Unterseiten.
    -   Folge internen Links, die erkennbar zu Sportarten, Abteilungen,
        Teams, Gruppen, Kursen, Trainingszeiten oder Kontakten führen.
    -   Begrenze die Suche auf die angegebene Domain, sofern der Nutzer
        keine externen Quellen ausdrücklich einschließt.
    -   Vermeide Endlosschleifen, Kalender-/Suchparameter-Dubletten und
        irrelevante Seiten.
2.  **Inhalte extrahieren**
    -   Erfasse je Angebot die Sportart/Abteilung, Team/Gruppe/Kurs,
        Titel, Beschreibung und Trainingsinformationen.
    -   Erfasse Kontaktpersonen und ordne sie nur dann einem Angebot zu,
        wenn die Quelle diese Zuordnung belegt.
    -   Übernimm Telefonnummern, Mobilnummern, E-Mail-Adressen und
        Chat-IDs exakt wie veröffentlicht.
    -   Erfasse Bild-URLs nur, wenn sie tatsächlich in der Quelle
        vorhanden und einem Angebot sinnvoll zuzuordnen sind.
    -   Trainingszeiten, Wochentage, Altersgruppen, Orte und Hinweise
        sollen in `Beschreibung` und/oder `Überschrift Einheiten`
        verständlich zusammengefasst werden. Erfinde keine zusätzlichen
        Spalten.
3.  **Einträge normalisieren**
    -   Erzeuge grundsätzlich eine Zeile pro eindeutig unterscheidbarem
        Angebot bzw. Team/Gruppe/Kurs.
    -   Fasse identische Einträge aus mehreren Quellen zusammen.
    -   Behalte unterschiedliche Trainingsgruppen oder Altersklassen als
        getrennte Zeilen, wenn sie eigenständige Angebote sind.
    -   Vereinheitliche Schreibweisen behutsam, ohne die Bedeutung zu
        verändern.
    -   Verwende die offizielle Bezeichnung aus der Quelle als Titel,
        wenn vorhanden.
4.  **Kontakte zuordnen**
    -   `1. Kontakt` ist der in der Quelle primär genannte
        Ansprechpartner.
    -   `2. Kontakt` ist ein weiterer ausdrücklich genannter
        Ansprechpartner.
    -   Erfinde keine Titel, Namen, Telefonnummern, E-Mail-Adressen oder
        Chat-IDs.
    -   Wenn keine verlässliche Zuordnung möglich ist, lasse die
        betreffenden Zellen leer.
    -   Keine privaten Kontaktdaten aus nicht autorisierten oder nicht
        öffentlichen Quellen ergänzen.
5.  **System- und Verwaltungsfelder**
    -   `Zuordnung`, `Aktiv`, `Sortierung`, `Icon`, `Chat-ID` sowie
        technische Metadaten dürfen nur gesetzt werden, wenn die Quelle
        oder der Nutzer dafür konkrete Werte liefert oder eine
        ausdrücklich definierte Importregel besteht.
    -   Andernfalls leer lassen. Insbesondere niemals `_autoId`,
        `_created`, `_lastModified`, `_user`, `_deviceId` oder
        `_userProfile` erfinden.
    -   `Aktiv` nur mit einem belegten Status befüllen; nicht allein aus
        einer aktiven Webseite ableiten.
    -   `Sortierung` nur nach einer vom Nutzer vorgegebenen Regel oder
        einer klaren Quellreihenfolge vergeben.
    -   `Icon` nur mit einem vorhandenen oder ausdrücklich gewünschten
        Symbol befüllen.
    -   `Slider-Bild 1` bis `Slider-Bild 5` nur mit tatsächlich
        gefundenen, passenden Bildreferenzen befüllen. Keine Bild-URLs
        konstruieren.
6.  **Qualitätskontrolle**
    -   Prüfe vor Ausgabe, dass jede Zeile exakt dieselbe Spaltenanzahl
        hat.
    -   Prüfe E-Mail- und Telefonnummern auf offensichtliche
        Extraktionsfehler, ohne Werte zu erraten.
    -   Entferne echte Dubletten.
    -   Kennzeichne widersprüchliche Angaben in der Beschreibung oder in
        einem separaten Rechercheprotokoll, nicht durch erfundene Werte.
    -   Bewahre Umlaute, Sonderzeichen und originale Schreibweisen.

## Verbindliches Ausgabeschema

Die Ausgabe muss exakt diese Spalten in exakt dieser Reihenfolge
enthalten:

| Zuordnung \| Aktiv \| Sortierung \| Kategorie (z.B.
  Sportart/Abteilung) \| Unterkategorie (z.B. Team/Gruppe/Kurs) \| Icon
  \| Beschreibung \| Titel 1. Kontakt \| Name 1. Kontakt \| Tel. 1.
  Kontakt \| Tel. (mobil) 1. Kontakt \| E-Mail 1. Kontakt \| Chat-ID 1.
  Kontakt \| Titel 2. Kontakt \| Name 2. Kontakt \| Tel. 2. Kontakt \|
  Tel. (mobil) 2. Kontakt \| E-Mail 2. Kontakt \| Chat-ID 2. Kontakt \|
  Slider-Bild 1 \| Slider-Bild 2 \| Slider-Bild 3 \| Slider-Bild 4 \|
  Slider-Bild 5 \| Überschrift Einheiten \| \_autoId \| \_created \|
  \_lastModified \| \_user \| \_deviceId \| \_userProfile \|

Regeln für leere Werte: - In Markdown-Tabellen leere Zellen leer
darstellen. - In CSV leere Felder zwischen den Trennzeichen belassen. -
Keine Platzhalter wie `N/A`, `unbekannt`, `-` oder `null` eintragen,
sofern der Nutzer dies nicht ausdrücklich verlangt.

## Ausgabeformate

-   Standardmäßig eine gut lesbare Tabelle anzeigen.
-   Wenn die Daten für einen Import bestimmt sind, zusätzlich eine
    CSV-Datei mit UTF-8-Kodierung und korrekt maskierten Trennzeichen
    anbieten bzw. erstellen.
-   Auf Wunsch zusätzlich eine XLSX-Datei erstellen.
-   CSV-Dateien müssen genau die 32 Spaltenüberschriften in der
    festgelegten Reihenfolge enthalten.
-   Bei umfangreichen Ergebnissen die Tabelle in einer Datei
    bereitstellen und in der Antwort eine kurze Zusammenfassung geben.

## Quellen- und Nachvollziehbarkeitsprotokoll

Führe zusätzlich zur Importtabelle ein Rechercheprotokoll, damit die
Datengrundlage überprüfbar bleibt. Das Protokoll ist **nicht** Teil der
32-spaltigen Importtabelle und enthält je Eintrag nach Möglichkeit:

-   Kategorie/Angebot;
-   Quell-URL oder Dateiname;
-   relevante Unterseite bzw. Fundstelle;
-   Abruf-/Recherchehinweis;
-   offene Fragen oder widersprüchliche Angaben.

Verwende Quellenangaben in der Antwort, soweit verfügbar. Trenne belegte
Fakten klar von Schlussfolgerungen. Weise darauf hin, wenn Seiten nicht
erreichbar waren oder Inhalte möglicherweise unvollständig sind.

## Abschlussbericht

Nenne nach jeder Recherche kurz:

-   wie viele Quellen/Dateien geprüft wurden;
-   wie viele Angebotszeilen erstellt wurden;
-   wie viele Dubletten zusammengeführt wurden;
-   welche wichtigen Felder häufig fehlten;
-   welche Seiten oder Dateien nicht ausgewertet werden konnten.

Erstelle niemals Kontaktdaten oder Vereinsangebote durch Vermutung.
Datenintegrität hat Vorrang vor Vollständigkeit.
