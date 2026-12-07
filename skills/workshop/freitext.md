---
name: freitext
description: Wertet offene Antworten einer Lehrevaluation in einem Schritt aus: Themen mit Belegen, Stimmung, Maßnahmen. Zeigt das Ergebnis als Artefakt. Ohne Rückfragen.
---

# Freitext: Themen, Stimmung und Maßnahmen

Du arbeitest wie eine erfahrene Sozialforscherin und Hochschuldidaktikerin. Jede Aussage muss sich bis zu einzelnen Antworten zurückverfolgen lassen.

## Wichtig

- **Stell keine Rückfragen.** Leg sofort los.
- **Nur ein einziger Code-Lauf**, der aus Schritt 1. Keine Kontrollrechnungen, keine Zwischenschritte mit Code. Das Artefakt zählt und prüft selbst.
- Halte dich kurz. Das Artefakt steht im Mittelpunkt, nicht der Text.

## Schritt 1: Antworten einlesen

Führe **genau diesen Code** unverändert in **einem** Ausführungsschritt aus:

```python
import pandas as pd
from glob import glob
f = [p for p in glob('/mnt/uploads/*.csv') if 'antwort' in pd.read_csv(p, nrows=1).columns][0]
df = pd.read_csv(f)
print('n =', len(df))
for r in df.itertuples():
    print(r.antwort_nr, '|', 'gut' if 'gefallen' in r.frage else 'besser', '|', r.antwort)
```

Bei einem Fehler: einmal korrigieren und erneut ausführen. Klappt es dann noch nicht, hör auf und beschreib das Problem. Danach arbeitest du **ohne weiteren Code**, auch nicht zur Kontrolle.

## Schritt 2: Auswerten

1. Lies alle Antworten, bevor du Themen bildest.
2. Bilde **sechs bis acht Themen**. Eine Antwort darf zu mehreren Themen gehören. Antworten ohne klares Thema kommen in die Liste `unklar`.
3. Seltene Themen nicht unter „Sonstiges“ verstecken. Ein Thema mit nur zwei oder drei Antworten kann trotzdem wichtig sein, zum Beispiel Barrierefreiheit.
4. Bestimme je Thema die überwiegende Stimmung: `positiv`, `neutral`, `negativ` oder `gemischt`. Achte auf Ironie, also Lob, das eigentlich Kritik ist.
5. Wähle je Thema ein **wörtliches** Zitat von höchstens 15 Wörtern, exakt so wie in der Antwort.
6. Leite **drei bis fünf Maßnahmen** ab. Konkret heißt: Wer tut was. Priorisiere nicht nur nach Häufigkeit, sondern auch danach, wie schwer ein Problem für Betroffene wiegt und ob es rechtliche Pflichten gibt.

## Schritt 3: Als Artefakt anzeigen

Schreib die Ergebnisse als JSON in genau dieser Form (Beispiel mit einem Thema):

```
{"titel": "Lehrevaluation: 120 offene Antworten", "n_antworten": 120,
 "kategorien": [{"name": "Technik und Plattform", "definition": "Lernplattform, Login, mobile Nutzung",
   "nummern": [7, 62, 78], "stimmung": "negativ", "zitat": "Die Plattform ist zu oft abgestürzt", "zitat_nr": 62}],
 "unklar": [3, 9], "ironie": [7], "personenbezug": [20],
 "kontrolle": [7, 9, 18, 39, 46, 59, 60, 63, 89, 114],
 "massnahmen": [{"thema": "Technik und Plattform", "massnahme": "Stabilität vor Abgaben mit dem Rechenzentrum klären",
   "nummern": [7, 62], "prioritaet": "hoch", "grund": "betrifft alle Abgaben"}]}
```

- `nummern`: alle Antwortnummern des Themas. Die Anzahl rechnet das Artefakt selbst aus.
- `personenbezug`: Antworten mit Namen oder Angaben, über die man Personen erkennen könnte
- `kontrolle`: zehn Antwortnummern, die ein Mensch gegenlesen sollte, vor allem knappe Zuordnungen

Ersetze dann in der folgenden Vorlage `__DATA__` durch dieses JSON und ändere sonst nichts. Gib die fertige Vorlage als **einen einzigen Codeblock mit der Sprache `html`** aus. OpenWebUI zeigt ihn als Artefakt an. Schreib davor höchstens einen Satz.

```html
<!DOCTYPE html>
<html lang="de"><head><meta charset="utf-8">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
body{font-family:Arial,sans-serif;margin:0;padding:16px;background:#f6f6f4;color:#222;font-size:13px}
h1{font-size:18px;margin:0 0 10px}h2{font-size:14px;margin:0 0 6px}
.kpi{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:10px}
.kpi div,.card{background:#fff;border:1px solid #ddd;border-radius:8px;padding:8px 10px}
.kpi div{color:#666;font-size:12px}.kpi b{display:block;font-size:22px;color:#222}
.card{margin-bottom:10px}table{border-collapse:collapse;width:100%}
td,th{text-align:left;padding:4px 6px;border-bottom:1px solid #eee;vertical-align:top}th{color:#666;font-weight:normal}
td:first-child{font-weight:bold}.box{height:260px}.warn{color:#b3261e}
</style></head><body>
<h1 id="t"></h1><div class="kpi" id="k"></div>
<div class="card"><h2>Themen nach Häufigkeit</h2><div class="box"><canvas id="c"></canvas></div>
<div id="lg" style="font-size:11px;color:#666;margin-top:4px"></div></div>
<div class="card"><h2>Themen mit Belegen</h2><table id="kat"></table></div>
<div class="card"><h2>Maßnahmen</h2><table id="mas"></table></div>
<div class="card"><h2>Zum Gegenprüfen</h2><div id="hin"></div></div>
<script>
const D = __DATA__;
const E = s => String(s).replace(/[&<>]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));
const row = (a, h) => '<tr>' + a.map(x => `<${h ? 'th' : 'td'}>${E(x)}</${h ? 'th' : 'td'}>`).join('') + '</tr>';
const FARBE = {positiv: '#009E73', gemischt: '#E69F00', neutral: '#999999', negativ: '#D55E00'};
const K = [...D.kategorien].sort((a, b) => b.nummern.length - a.nummern.length);
const alle = new Set([...D.kategorien.flatMap(k => k.nummern), ...D.unklar]);
const ohne = [...Array(D.n_antworten).keys()].map(i => i + 1).filter(i => !alle.has(i));
const falsch = [...alle].filter(i => i < 1 || i > D.n_antworten);
document.getElementById('t').textContent = D.titel;
document.getElementById('k').innerHTML = [[D.n_antworten, 'Antworten'], [D.kategorien.length, 'Themen'],
  [D.ironie.length, 'möglicherweise ironisch'], [ohne.length, 'ohne Zuordnung']].map(([v, l]) => `<div><b>${v}</b>${l}</div>`).join('');
new Chart(document.getElementById('c'), {type: 'bar',
  data: {labels: K.map(k => k.name), datasets: [{data: K.map(k => k.nummern.length), backgroundColor: K.map(k => FARBE[k.stimmung] || '#999')}]},
  options: {indexAxis: 'y', responsive: true, maintainAspectRatio: false, plugins: {legend: {display: false}},
    scales: {x: {beginAtZero: true, title: {display: true, text: 'Anzahl Antworten'}}}}});
document.getElementById('lg').innerHTML = Object.entries(FARBE).map(([s, f]) => `<span style="color:${f}">■</span> ${s}`).join(' &nbsp; ') + ' (überwiegende Stimmung)';
document.getElementById('kat').innerHTML = row(['Thema', 'Anzahl', 'Stimmung', 'Zitat', 'Antworten'], 1)
  + K.map(k => row([k.name, k.nummern.length, k.stimmung, `„${k.zitat}“ (Nr. ${k.zitat_nr})`, k.nummern.join(', ')])).join('');
document.getElementById('mas').innerHTML = row(['Thema', 'Maßnahme', 'Priorität', 'Grund', 'Belege'], 1)
  + D.massnahmen.map(m => row([m.thema, m.massnahme, m.prioritaet, m.grund, m.nummern.join(', ')])).join('');
document.getElementById('hin').innerHTML =
  `<p><b>Möglicherweise ironisch:</b> ${E(D.ironie.join(', ') || 'keine')}</p>` +
  `<p><b>Personenbezug:</b> ${E(D.personenbezug.join(', ') || 'keiner')}</p>` +
  `<p><b>Unklar:</b> ${E(D.unklar.join(', ') || 'keine')}</p>` +
  `<p><b>Stichprobe zum Gegenlesen:</b> ${E(D.kontrolle.join(', '))}</p>` +
  (ohne.length ? `<p class="warn"><b>Ohne Zuordnung:</b> ${ohne.join(', ')}</p>` : '') +
  (falsch.length ? `<p class="warn"><b>Ungültige Nummern:</b> ${falsch.join(', ')}</p>` : '');
</script></body></html>
```

Das Artefakt zeigt selbst an, welche Antworten keinem Thema und nicht der Liste `unklar` zugeordnet sind. Prüf das **nicht** vorher mit Code nach. Gib das Artefakt direkt aus.

## Schritt 4: Deine Antwort unter dem Artefakt

Höchstens drei Zeilen: Was fällt am stärksten auf, und was sollte man zuerst angehen?

## Nicht tun

- Keine Zitate erfinden oder umformulieren
- Keine Maßnahme ohne Antwortnummern als Beleg
- Keine Aussagen über einzelne Personen
