# Skills für die Datenauswertung mit KI

Zwei Sätze mit je drei Skills. Beide folgen demselben Ablauf: erst prüfen, dann auswerten, dann offene Antworten auswerten.

## `allgemein/`: für eigene Daten

| Skill | Wofür | Was der Code macht | Was das Sprachmodell macht | Was Sie entscheiden |
|---|---|---|---|---|
| `datencheck` | jede Tabelle, vor jeder Auswertung | Spalten erkennen, Steckbrief, Dubletten, Ausreißer, ungleich verteilte Lücken, Personenbezug | Rollen vorschlagen, Auffälligkeiten einordnen, Fragen stellen | Ihre Frage, gültige Bereiche, Umgang mit Dubletten und Ausreißern |
| `auswertung` | Tabelle mit Zahlen | bereinigen nach Plan, Kennwerte je Gruppe, Rangkorrelation, Warnungen, vier Grafiken | Ergebnis erklären, Fakt, Hypothese und Annahme trennen | ob weitergehende Modelle nötig sind |
| `offene-antworten` | Freitext, zum Beispiel aus Evaluationen | Antworten einlesen, Zuordnung zählen, Vollständigkeit und Zitate prüfen | Kategoriensystem vorschlagen, zuordnen, Maßnahmen ableiten | ob das Kategoriensystem passt |

Der Grundgedanke: **Der Code rechnet, das Sprachmodell ordnet ein, der Mensch entscheidet.** Kennzahlen rechnet fester Code, damit sie nachprüfbar und bei jedem Lauf gleich sind. Was sich nicht in feste Regeln fassen lässt, übernimmt das Sprachmodell. Entscheidungen, die das Ergebnis verändern, fragen die Skills nach, statt sie still zu treffen.

`datencheck` endet mit einem Auswertungsplan (`PLAN`). Den übernimmt `auswertung` im selben Chat. Lassen Sie deshalb Schritt 1 und 2 im selben Chat laufen.

### Bewusste Entscheidungen

- **Rangkorrelation (Spearman) statt Pearson.** Lerndaten sind meist schief (Logins, Minuten) oder Rangfolgen mit wenigen Stufen (Noten). Pearson unterstellt einen geradlinigen Zusammenhang und reagiert stark auf Ausreißer.
- **Keine Modelle ohne Rückfrage.** Transformationen, logistische oder ordinale Modelle schlägt `auswertung` vor, rechnet sie aber nicht von selbst. Solche Modelle sollten statistisch geprüft werden.
- **Ausreißer werden markiert, nicht gelöscht**, außer Sie entscheiden das anders. Auffällig heißt nicht falsch.
- **Zitate werden per Code geprüft.** `offene-antworten` meldet jedes Zitat, das nicht wörtlich in der Antwort steht, und jede Antwort ohne Zuordnung.
- **Falsche Datei wird erkannt.** Findet `offene-antworten` keine Freitextspalte, hält der Skill an.

### Grenzen

- Getestet mit den beiden Workshop-Datensätzen und einem anders aufgebauten Testdatensatz (Semikolon, Dezimalkomma, Datum, Ja/Nein-Ergebnis). In OpenWebUI noch nicht im Kurs erprobt.
- Gültige Bereiche (etwa Noten von 1,0 bis 5,0) kann kein Code kennen. Sie kommen von Ihnen.
- Die Themen in `offene-antworten` sind eine Einschätzung des Sprachmodells und können zwischen zwei Läufen abweichen. Eine Stichprobe von Hand gegenlesen.
- Grafiken entstehen mit matplotlib. Ob sie im Chat angezeigt werden, hängt vom Werkzeug ab.

## `workshop/`: für die Beispieldatensätze

Die Fassungen aus dem Workshop am 7.12.2026. Spaltennamen, gültige Bereiche und die Ausreißerregel stehen fest im Code, damit alle Gruppen dieselben Zahlen bekommen und die Läufe schnell sind. Ergebnisse erscheinen als HTML-Artefakt neben dem Chat (OpenWebUI, mit Code-Interpreter). `dashboard.md` rechnet dabei mit der Pearson-Korrelation; für eigene Auswertungen ist die Rangkorrelation in `allgemein/auswertung.md` die passendere Wahl, die Begründung steht dort.

| Datei | Datensatz |
|---|---|
| `datencheck.md` | A |
| `dashboard.md` | A |
| `freitext.md` | B |
