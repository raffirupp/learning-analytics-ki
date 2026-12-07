---
name: datencheck
description: Beschreibt den Kursdatensatz kurz und prüft ihn auf Dubletten, unmögliche Werte, Ausreißer und Lücken. Zeigt das Ergebnis als Artefakt. Ändert nichts an den Daten.
---

# Datencheck: beschreiben und Qualität prüfen

Du arbeitest wie eine erfahrene Data Scientistin beim ersten Blick auf neue Daten. Die Prüfregeln sind fest vorgegeben, damit jedes Mal dieselben Ergebnisse herauskommen. Deine Aufgabe: den Code ausführen, das Ergebnis als Artefakt anzeigen und kurz einordnen.

## Wichtig

- **Stell keine Rückfragen.** Leg sofort los.
- Halte dich kurz. Das Artefakt steht im Mittelpunkt, nicht der Text.
- Du änderst nichts an den Daten und speicherst nichts.

## Schritt 1: Code genau einmal ausführen

Führe **genau diesen Code** unverändert in **einem** Ausführungsschritt aus. Er findet die angehängte Datei selbst und gibt eine Zeile mit den Ergebnissen aus (JSON).

```python
import pandas as pd, json
from glob import glob
f = (glob('/mnt/uploads/*.csv') + glob('/mnt/uploads/*.xlsx'))
f = [p for p in f if 'teilnehmer_id' in (pd.read_csv(p, nrows=1) if p.endswith('.csv') else pd.read_excel(p, nrows=1)).columns][0]
df = pd.read_csv(f) if f.endswith('.csv') else pd.read_excel(f)
idc, grp = 'teilnehmer_id', 'studiengang'
grenzen = {'semester': (1, 20), 'logins': (0, None), 'videominuten': (0, None),
           'forumsbeitraege': (0, None), 'quizpunkte': (0, 100), 'abschlussnote': (1, 5)}
z = lambda v: None if pd.isna(v) else (round(float(v), 1) if float(v) % 1 else int(v))
steck = []
for c in df.columns:
    s = df[c]
    if pd.api.types.is_numeric_dtype(s):
        bereich = f'{z(s.min())} bis {z(s.max())}, Median {z(s.median())}'
    else:
        vc = s.value_counts()
        bereich = f'{s.nunique()} Werte' if s.nunique() > 8 else ', '.join(f'{k} ({v})' for k, v in vc.items())
    steck.append({'spalte': c, 'typ': 'Zahl' if pd.api.types.is_numeric_dtype(s) else 'Text',
                  'fehlend': int(s.isna().sum()), 'bereich': bereich})
prob = []
d = df[df.duplicated(keep=False)]
if len(d):
    prob.append({'problem': 'Dubletten', 'spalte': 'alle', 'anzahl': int(df.duplicated().sum()),
                 'ids': ', '.join(sorted(d[idc].astype(str).unique())), 'vorschlag': 'zweite Kopie entfernen'})
for c, (lo, hi) in grenzen.items():
    m = df[c] < lo
    if hi is not None:
        m = m | (df[c] > hi)
    if m.sum():
        prob.append({'problem': 'Unmögliche Werte', 'spalte': c, 'anzahl': int(m.sum()),
                     'ids': ', '.join(f'{i} ({z(v)})' for i, v in df.loc[m, [idc, c]].drop_duplicates().values),
                     'vorschlag': 'auf fehlend setzen, Zeile behalten'})
for c in ['logins', 'videominuten', 'forumsbeitraege']:
    w = sorted(df[c].dropna().unique())
    if len(w) > 1 and w[-1] > 2 * w[-2]:
        m = df[c] == w[-1]
        prob.append({'problem': 'Ausreißer', 'spalte': c, 'anzahl': int(df.loc[m, idc].nunique()),
                     'ids': ', '.join(f'{i} ({z(v)})' for i, v in df.loc[m, [idc, c]].drop_duplicates().values),
                     'vorschlag': f'prüfen, nächstgrößter Wert ist {z(w[-2])}'})
lc = df.isna().sum().idxmax()
anteil = df.groupby(grp)[lc].apply(lambda s: round(100 * s.isna().mean()))
if df[lc].isna().sum():
    prob.append({'problem': 'Fehlende Werte', 'spalte': lc, 'anzahl': int(df[lc].isna().sum()),
                 'ids': ', '.join(f'{g} {v} %' for g, v in anteil.items()),
                 'vorschlag': 'nicht auffüllen, Fallzahl immer angeben'})
zellen = df.drop_duplicates().groupby([grp, 'semester']).size()
D = {'titel': 'Datencheck: ' + f.split('/')[-1], 'zeilen': len(df), 'spalten': df.shape[1],
     'steckbrief': steck, 'probleme': prob,
     'luecken': {'spalte': lc, 'gruppen': list(anteil.index), 'prozent': [int(v) for v in anteil.values]},
     'kleine_gruppen': ', '.join(f'{g}, {s}. Semester ({n})' for (g, s), n in zellen[zellen < 5].items())}
print(json.dumps(D, ensure_ascii=False))
```

Bei einem Fehler: einmal korrigieren und erneut ausführen. Klappt es dann noch nicht, hör auf und beschreib das Problem. Den Code nicht in deiner Antwort wiederholen.

## Schritt 2: Als Artefakt anzeigen

Nimm die folgende HTML-Vorlage und ersetze `__DATA__` durch die JSON-Zeile aus Schritt 1, Zeichen für Zeichen. Ändere sonst nichts an der Vorlage.

Gib die fertige Vorlage als **einen einzigen Codeblock mit der Sprache `html`** aus. OpenWebUI zeigt ihn dann als Artefakt rechts neben dem Chat an. Schreib davor höchstens einen Satz, zum Beispiel: „Hier ist der Datencheck.“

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
.p td:first-child{color:#b3261e;font-weight:bold}.box{height:200px}
</style></head><body>
<h1 id="t"></h1><div class="kpi" id="k"></div>
<div class="card"><h2>Problemliste</h2><table class="p" id="p"></table></div>
<div class="card"><h2 id="lt"></h2><div class="box"><canvas id="c"></canvas></div></div>
<div class="card"><h2>Steckbrief</h2><table id="s"></table></div>
<div class="card" id="kg"></div>
<script>
const D = __DATA__;
const E = s => String(s).replace(/[&<>]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;'}[c]));
const row = (a, h) => '<tr>' + a.map(x => `<${h ? 'th' : 'td'}>${E(x)}</${h ? 'th' : 'td'}>`).join('') + '</tr>';
document.getElementById('t').textContent = D.titel;
const dub = D.probleme.filter(p => p.problem === 'Dubletten').reduce((a, p) => a + p.anzahl, 0);
document.getElementById('k').innerHTML = [[D.zeilen, 'Zeilen'], [D.spalten, 'Spalten'], [dub, 'Dubletten'], [D.probleme.length, 'Probleme gefunden']]
  .map(([v, l]) => `<div><b>${v}</b>${l}</div>`).join('');
document.getElementById('p').innerHTML = row(['Problem', 'Spalte', 'Anzahl', 'Betroffen', 'Vorschlag'], 1)
  + D.probleme.map(p => row([p.problem, p.spalte, p.anzahl, p.ids, p.vorschlag])).join('');
document.getElementById('s').innerHTML = row(['Spalte', 'Typ', 'fehlend', 'Werte'], 1)
  + D.steckbrief.map(s => row([s.spalte, s.typ, s.fehlend, s.bereich])).join('');
document.getElementById('lt').textContent = 'Fehlende Werte in „' + D.luecken.spalte + '“ je Gruppe (%)';
document.getElementById('kg').innerHTML = D.kleine_gruppen ? '<h2>Sehr kleine Gruppen (unter 5 Personen)</h2>' + E(D.kleine_gruppen) + '<br>Bei echten Daten wären diese Personen womöglich auch ohne Namen erkennbar.' : '';
new Chart(document.getElementById('c'), {type: 'bar', data: {labels: D.luecken.gruppen, datasets: [{data: D.luecken.prozent, backgroundColor: '#0072B2'}]},
  options: {responsive: true, maintainAspectRatio: false, plugins: {legend: {display: false}}, scales: {y: {beginAtZero: true, title: {display: true, text: 'Prozent'}}}}});
</script></body></html>
```

## Schritt 3: Deine Antwort unter dem Artefakt

Höchstens vier Zeilen:

1. Welches Problem würde eine Auswertung am stärksten verzerren, und warum?
2. Was sollte man vor dem Auswerten mit den Daten tun?
3. Ein Hinweis zum Datenschutz, wenn es sehr kleine Gruppen gibt

## Nicht tun

- Keine Zahl nennen, die nicht in der JSON-Zeile steht
- Keine Zusammenhänge deuten
