# Datenauswertung und Learning Analytics mithilfe von KI

Material zum Workshop „Datenauswertung und Learning Analytics mithilfe von KI: Möglichkeiten und Grenzen praktisch erproben“ am 7. Dezember 2026 in der Reihe „KI in der Lehre. Special zum Jahresausklang“ (Berlin).

Workshopleitung: Raffael Ruppert

## Was hier liegt

| Ordner | Inhalt |
|---|---|
| `skills/allgemein/` | Drei Skills für die Auswertung eigener Daten: Datencheck, Auswertung, offene Antworten |
| `skills/workshop/` | Die drei Skills aus dem Workshop, auf die beiden Beispieldatensätze zugeschnitten |
| `daten/` | Zwei vollständig synthetische Übungsdatensätze als CSV, dazu eine Beschreibung der Spalten |
| `dashboard/` | Ein Beispiel-Dashboard aus Datensatz A als einzelne HTML-Datei |
| `folien/` | Die Folien zum Workshop als PDF |

**Datensatz A** beschreibt einen fiktiven Onlinekurs „Einführung in die Statistik“ mit 400 Zeilen: Studiengang, Semester, Logins, Videominuten, Forumsbeiträge, Quizpunkte und Abschlussnote.

**Datensatz B** enthält 120 fiktive offene Antworten aus einer Lehrevaluation zum selben Kurs.

Alle Daten sind ausgedacht und betreffen keine echten Personen. Die Datensätze enthalten **absichtlich Fehler und Fallstricke**. Sie sollen zeigen, wo KI-Auswertungen überzeugen und wo man genau hinschauen muss. Die Folien gehen auf einzelne Fallstricke ein, etwa auf zwei Noten, die es so nicht geben kann. Eine vollständige Auflösung liegt bewusst nicht bei: Das Suchen ist die Übung.

## Die Skills

Beide Sätze folgen demselben Ablauf in drei Schritten:

| Schritt | Allgemein | Workshop-Fassung | Was passiert |
|---|---|---|---|
| 1 | `datencheck` | `datencheck` | Steckbrief der Tabelle, Auffälligkeiten, Datenschutz |
| 2 | `auswertung` | `dashboard` | Bereinigung, Kennwerte, Zusammenhänge, Grafiken |
| 3 | `offene-antworten` | `freitext` | Themen, Stimmung und Maßnahmen mit Belegen |

**Für eigene Daten: `skills/allgemein/`.** Diese Skills erkennen Spalten selbst, schlagen Entscheidungen vor und fragen nach, bevor sie rechnen. Die Aufteilung: Der Code rechnet, das Sprachmodell ordnet ein, der Mensch entscheidet. Mehr dazu in `skills/README.md`.

**Für die Beispieldaten: `skills/workshop/`.** Hier stehen Spaltennamen, gültige Bereiche und die Regel für Ausreißer fest im Code. Deshalb liefern `datencheck` und `dashboard` bei jedem Lauf dieselben Zahlen, aber nur für Datensatz A. `freitext` erwartet die Spalten von Datensatz B. Mit anderen Daten funktionieren diese drei so nicht.

### So nutzen Sie die Skills in OpenWebUI

1. Unter **Arbeitsbereich › Skills** einen neuen Skill anlegen und den Inhalt einer Datei einfügen, inklusive des Kopfteils zwischen den beiden `---`.
2. Einen neuen Chat öffnen und den **Code-Interpreter** einschalten.
3. Die CSV- oder Excel-Datei anhängen, `$` ins Eingabefeld tippen und den Skill aus der Liste wählen.

Die allgemeinen Skills funktionieren auch in anderen Chat-Werkzeugen mit Code-Ausführung. Dort den Inhalt der Datei als Anweisung einfügen oder als Projekt-Anweisung hinterlegen.

Mit echten personenbezogenen Daten nur in Werkzeugen arbeiten, die Ihre Hochschule freigegeben hat.

## Beispiel-Dashboard

`dashboard/index.html` lässt sich direkt im Browser öffnen. Die Datei ist eigenständig: sie enthält die Daten bereits und zeichnet die Diagramme selbst. Sie lädt nichts aus dem Internet nach und funktioniert deshalb auch offline. JavaScript muss aber aktiv sein. In der Dateivorschau mancher Handys wird JavaScript nicht ausgeführt, dann bleiben die Diagramme leer.

## Lizenz

Datensätze, Skills, Dashboard und Folien: Raffael Ruppert, 2026, lizenziert unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Ausgenommen sind Logos, Bilder Dritter und Screenshots fremder Anwendungen in den Folien.

Bitte nennen Sie bei einer Nachnutzung: „Raffael Ruppert, Datenauswertung und Learning Analytics mithilfe von KI, 2026, CC BY 4.0“.
