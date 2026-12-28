---
name: tpsk-fussball-spielplan
description: Liest alle aktuell geführten TPSK-1925-e.V.-Mannschaften und deren Spiele auf Fussball.de aus, verifiziert Spielorte und erstellt einen ICS-Kalender.
---

# Skill: TPSK-Fussball Spielplan zu Kalender

## Ziel
Auf Anfrage alle aktuell auf Fussball.de geführten Mannschaften des TPSK 1925 e.V. ermitteln, kommende Spiele erfassen, Spielorte anhand belastbarer Quellen recherchieren und eine importierbare ICS-Datei erstellen.

## Vereinsdaten
- Verein: TPSK 1925 e.V., Köln
- Vereinsseite: https://www.fussball.de/verein/tpsk-1925-ev-mittelrhein/-/id/00ES8GN914000051VV0AG08LVUPGND5I#!/
- Zeitzone: Europe/Berlin

**Wichtig:** Es gibt absichtlich keine fest hinterlegte Mannschaftsliste. Anzahl, Namen, Altersklassen, Team-IDs und Saisonkennungen können sich ändern. Bei jedem Lauf alle aktuell geführten Mannschaften direkt auf der Vereinsseite neu ermitteln. Keine Mannschaft aus früheren Läufen ungeprüft übernehmen.

## Arbeitsablauf
1. Saison und gewünschten Zeitraum bestimmen. Standard ist die aktuell auf Fussball.de verfügbare Saison und alle kommenden Spiele.
2. Vereinsseite öffnen und sämtliche aktuell aktiven Mannschaften erfassen – einschließlich Jugendteams und neu hinzugekommener Teams. Mannschaften, die dort nicht mehr geführt werden, nicht weiter berücksichtigen.
3. Für jede aktuell geführte Mannschaft den Spielplan öffnen und Liga-, Pokal-, Freundschafts- und Turnierspiele im gewünschten Zeitraum erfassen.
4. Je Spiel dokumentieren: TPSK-Mannschaft, Gegner, Datum, Anstoßzeit, Wettbewerb/Spielart, Heim/Auswärts, Spielstätte, Adresse, Spiel-Link und Mannschafts-Link.
5. Termine mit den Begegnungsdetails abgleichen. Verschobene/abgesagte Spiele korrekt kennzeichnen und Dubletten entfernen.
6. Spielorte recherchieren: zuerst Fussball.de, dann offizielle Vereins-, Verbands- oder Betreiberseiten. Bei Turnieren den konkreten Austragungsort prüfen.
7. Keine Adresse, Uhrzeit, Dauer oder Spielstätte erfinden. Unbestätigte Orte leer lassen und in der Beschreibung mit „Spielort nicht verifiziert – vor Abfahrt prüfen“ kennzeichnen.
8. Eine ICS-Datei erstellen und vor Ausgabe auf Vollständigkeit und Syntax prüfen.

## Spielortregeln
Als bekannte Referenz für TPSK-Heimspiele gilt:
Kunstrasenplatz TPSK, Freimersdorfer Weg 4, 50829 Köln-Bocklemünd, Deutschland.

Diese Adresse nur für tatsächliche TPSK-Heimspiele verwenden und nach Möglichkeit aktuell verifizieren. Für Auswärtsspiele muss die konkrete Sportanlage recherchiert werden. Die Adresse des gegnerischen Vereins ist nicht automatisch der Spielort. Bei fehlender belastbarer Bestätigung LOCATION leer lassen.

## ICS-Regeln
- UTF-8, iCalendar 2.0, `VCALENDAR` und einzelne `VEVENT`-Einträge.
- Zeitzone `Europe/Berlin` korrekt berücksichtigen.
- Jeder Termin erhält eine stabile eindeutige UID und einen DTSTAMP.
- SUMMARY z. B. „TPSK [Mannschaft] – Gegner“.
- LOCATION nur mit verifiziertem Spielort.
- DESCRIPTION enthält Wettbewerb, Heim/Auswärts, Spiel-Link, Mannschafts-Link und offene Hinweise.
- Keine Endzeit erfinden. Bei fehlender Anstoßzeit entweder keinen Uhrzeitwert vortäuschen oder einen ganztägigen Eintrag mit Hinweis „Uhrzeit noch offen“ anlegen.
- Vorläufige Daten als `STATUS:TENTATIVE` markieren.
- RFC-5545-Escaping und Zeilenfaltung beachten.
- Anzahl der ICS-Termine mit der geprüften Spielliste abgleichen.

## Ergebnis
Die ICS-Datei als herunterladbare Datei bereitstellen. Zusätzlich nennen:
- geprüfte Saison und Zeitraum
- Anzahl der aktuell ermittelten Mannschaften und Spiele
- Anzahl bestätigter Spielorte
- Spiele mit noch ungeklärtem Spielort oder Termin
- Quellenlinks zur Vereins- und Spielplanübersicht

Nicht behaupten, dass alle Spielorte vollständig sind, wenn einzelne nicht verifiziert werden konnten. Bei technischen Problemen klar benennen, welche Mannschaften oder Zeiträume nicht geprüft werden konnten.

## Beispielanfrage
„Aktualisiere den TPSK-Spielplan für die laufende Saison. Ermittle zuerst alle aktuell geführten Mannschaften auf Fussball.de, erfasse deren kommende Spiele, recherchiere die Spielorte und erstelle eine ICS-Datei. Kennzeichne fehlende Angaben und erfinde nichts.“

## Pflegehinweis
Die Skill-Anleitung enthält bewusst keine Teamnamen, Team-IDs oder Saison-URLs als feste Daten. Diese Informationen müssen bei jedem Lauf live von der Vereinsseite und den jeweils aktuellen Mannschaftsseiten bezogen werden.
