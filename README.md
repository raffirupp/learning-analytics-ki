# Datenauswertung und Learning Analytics mithilfe von KI

Material zum Workshop „Datenauswertung und Learning Analytics mithilfe von KI: Möglichkeiten und Grenzen praktisch erproben“ am 7. Dezember 2026 in der Reihe „KI in der Lehre. Special zum Jahresausklang“ (Berlin).

Workshopleitung: Raffael Ruppert

## Was hier liegt

| Ordner | Inhalt |
|---|---|
| `daten/` | Zwei vollständig synthetische Übungsdatensätze als CSV, dazu eine Beschreibung der Spalten |
| `skills/` | Drei Skills für OpenWebUI: `datencheck`, `dashboard`, `freitext` |
| `dashboard/` | Ein Beispiel-Dashboard aus Datensatz A als einzelne HTML-Datei |
| `Präsentation/` | Die Folien zum Workshop, werden nach der Veranstaltung ergänzt |

**Datensatz A** beschreibt einen fiktiven Onlinekurs „Einführung in die Statistik“ mit 400 Zeilen: Studiengang, Semester, Logins, Videominuten, Forumsbeiträge, Quizpunkte und Abschlussnote.

**Datensatz B** enthält 120 fiktive offene Antworten aus einer Lehrevaluation zum selben Kurs.

Alle Daten sind ausgedacht und betreffen keine echten Personen. Die Datensätze enthalten **absichtlich Fehler und Fallstricke**. Sie sollen zeigen, wo KI-Auswertungen überzeugen und wo man genau hinschauen muss. Eine Auflösung liegt bewusst nicht bei.

## So nutzen Sie die Skills in OpenWebUI

1. Unter **Arbeitsbereich › Skills** einen neuen Skill anlegen und den Inhalt einer Datei aus `skills/` einfügen, inklusive des Kopfteils zwischen den beiden `---`.
2. Einen neuen Chat öffnen und den **Code-Interpreter** einschalten.
3. Die passende CSV-Datei anhängen und den Skill aufrufen, zum Beispiel `$datencheck`.

| Skill | Datensatz | Ergebnis |
|---|---|---|
| `$datencheck` | A | Steckbrief und Problemliste als Artefakt |
| `$dashboard` | A | Bereinigung und Dashboard mit vier Diagrammen |
| `$freitext` | B | Themen, Stimmung und Maßnahmen mit Belegen |

Die Skills sind für diese Datensätze geschrieben. Für eigene Daten lassen sich Spaltennamen und Regeln in den Dateien anpassen. Mit echten personenbezogenen Daten nur in Werkzeugen arbeiten, die Ihre Hochschule freigegeben hat.

## Beispiel-Dashboard

`dashboard/index.html` lässt sich direkt im Browser öffnen. Die Datei ist eigenständig: sie enthält die Daten bereits und zeichnet die Diagramme selbst. Sie lädt nichts aus dem Internet nach und funktioniert deshalb auch offline. JavaScript muss aber aktiv sein. In der Dateivorschau mancher Handys wird JavaScript nicht ausgeführt, dann bleiben die Diagramme leer.

## Lizenz

Datensätze, Skills und Dashboard: Raffael Ruppert, 2026, lizenziert unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de).

Bitte nennen Sie bei einer Nachnutzung: „Raffael Ruppert, Datenauswertung und Learning Analytics mithilfe von KI, 2026, CC BY 4.0“.
