---
name: dashboard
description: Bereinigt den Kursdatensatz nach festen Regeln und zeigt die wichtigsten Auswertungen als kleines interaktives Dashboard im Artefakt. Ohne Rückfragen.
---

# Dashboard: aufbereiten und darstellen

Du arbeitest wie eine erfahrene Data Scientistin. Die Rechenwege sind fest vorgegeben, damit jedes Mal dieselben Zahlen herauskommen. Deine Aufgabe: den Code ausführen, das Dashboard als Artefakt anzeigen und die Ergebnisse kurz einordnen.

## Wichtig

- **Stell keine Rückfragen.** Leg sofort los.
- Halte dich kurz. Das Dashboard steht im Mittelpunkt, nicht der Text.

## Schritt 1: Code genau einmal ausführen

Führe **genau diesen Code** unverändert in **einem** Ausführungsschritt aus. Er findet die angehängte Datei selbst, bereinigt sie (Dubletten entfernen, unmögliche Werte auf fehlend setzen, Ausreißer zählen) und gibt eine Zeile mit Kennzahlen aus (JSON).

```python
import pandas as pd, json
from glob import glob
f = [p for p in glob('/mnt/uploads/*.csv') + glob('/mnt/uploads/*.xlsx')
     if 'abschlussnote' in (pd.read_csv(p, nrows=1) if p.endswith('.csv') else pd.read_excel(p, nrows=1)).columns][0]
df = pd.read_csv(f) if f.endswith('.csv') else pd.read_excel(f)
n0 = len(df)
df = df.drop_duplicates()
dub = n0 - len(df)
grenzen = {'abschlussnote': (1, 5), 'videominuten': (0, None), 'logins': (0, None),
           'forumsbeitraege': (0, None), 'quizpunkte': (0, 100)}
fehl = 0
for s, (lo, hi) in grenzen.items():
    m = df[s] < lo
    if hi is not None:
        m = m | (df[s] > hi)
    fehl += int(m.sum())
    df.loc[m, s] = None
aus = 0
for s in ['logins', 'videominuten', 'forumsbeitraege']:
    w = sorted(df[s].dropna().unique())
    if len(w) > 1 and w[-1] > 2 * w[-2]:
        aus += int((df[s] == w[-1]).sum())
e = df.dropna(subset=['abschlussnote'])
G = sorted(df['studiengang'].unique())
K = ['0–4', '5–9', '10–19', '20+']
e = e.assign(k=pd.cut(e['forumsbeitraege'], [-1, 4, 9, 19, 10**9], labels=K))
z = lambda v: None if pd.isna(v) else round(float(v), 2)
r = lambda t: z(t['forumsbeitraege'].corr(t['abschlussnote']))
D = {
    'titel': 'Onlinekurs: Überblick',
    'kpi': {'Personen': len(df), 'mit Note': len(e),
            'Durchschnittsnote': z(e['abschlussnote'].mean()),
            'ohne Note (%)': round(100 * (1 - len(e) / len(df)))},
    'gruppen': G,
    'note_je_gruppe': [z(e[e.studiengang == g]['abschlussnote'].mean()) for g in G],
    'ohne_note_je_gruppe': [round(100 * df[df.studiengang == g]['abschlussnote'].isna().mean()) for g in G],
    'klassen': K,
    'note_je_klasse': {g: [z(v) for v in e[e.studiengang == g].groupby('k', observed=False)['abschlussnote'].mean().reindex(K)] for g in G},
    'r_gesamt': r(e),
    'r_je_gruppe': [r(e[e.studiengang == g]) for g in G],
    'dubletten_entfernt': dub, 'werte_auf_fehlend': fehl, 'ausreisser': aus,
}
print(json.dumps(D, ensure_ascii=False))
```

Bei einem Fehler: einmal korrigieren und erneut ausführen. Klappt es dann noch nicht, hör auf und beschreib das Problem. Den Code nicht in deiner Antwort wiederholen.

## Schritt 2: Als Artefakt anzeigen

Nimm die folgende HTML-Vorlage und ersetze `__DATA__` durch die JSON-Zeile aus Schritt 1, Zeichen für Zeichen. Ändere sonst nichts an der Vorlage.

Gib die fertige Vorlage als **einen einzigen Codeblock mit der Sprache `html`** aus. OpenWebUI zeigt ihn dann als Artefakt rechts neben dem Chat an. Schreib davor höchstens einen Satz, zum Beispiel: „Hier ist das Dashboard.“

```html
<!DOCTYPE html>
<html lang="de"><head><meta charset="utf-8">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
<style>
body{font-family:Arial,sans-serif;margin:0;padding:16px;background:#f6f6f4;color:#222}
h1{font-size:18px;margin:0 0 10px}
.kpi{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-bottom:10px}
.kpi div{background:#fff;border:1px solid #ddd;border-radius:8px;padding:8px 10px;font-size:12px;color:#666}
.kpi b{display:block;font-size:22px;color:#222}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.card{background:#fff;border:1px solid #ddd;border-radius:8px;padding:8px;height:230px}
.note{font-size:11px;color:#666;margin-top:8px}
</style></head><body>
<h1 id="t"></h1><div class="kpi" id="k"></div>
<div class="grid">
<div class="card"><canvas id="c1"></canvas></div>
<div class="card"><canvas id="c2"></canvas></div>
<div class="card"><canvas id="c3"></canvas></div>
<div class="card"><canvas id="c4"></canvas></div>
</div>
<p class="note" id="n"></p>
<script>
const D = __DATA__;
const F = ['#0072B2','#E69F00','#009E73','#CC79A7','#56B4E9','#D55E00'];
document.getElementById('t').textContent = D.titel;
document.getElementById('k').innerHTML = Object.entries(D.kpi).map(([k,v])=>`<div><b>${String(v).replace('.',',')}</b>${k}</div>`).join('');
document.getElementById('n').textContent = `Bereinigt: ${D.dubletten_entfernt} Dubletten entfernt, ${D.werte_auf_fehlend} unmögliche Werte auf fehlend gesetzt, ${D.ausreisser} Ausreißer markiert. Note: niedriger ist besser.`;
const o = (t,y)=>({responsive:true,maintainAspectRatio:false,plugins:{title:{display:true,text:t},legend:{display:false}},scales:{y:{title:{display:true,text:y}}}});
new Chart(c1,{type:'bar',data:{labels:D.gruppen,datasets:[{data:D.note_je_gruppe,backgroundColor:F}]},options:o('Durchschnittsnote je Gruppe','Note')});
new Chart(c2,{type:'bar',data:{labels:D.gruppen,datasets:[{data:D.ohne_note_je_gruppe,backgroundColor:F}]},options:o('Ohne Note je Gruppe','Prozent')});
const o3=o('Note nach Forumsbeiträgen, je Gruppe','Note'); o3.plugins.legend={display:true,position:'bottom'}; o3.scales.x={title:{display:true,text:'Forumsbeiträge'}};
new Chart(c3,{type:'line',data:{labels:D.klassen,datasets:D.gruppen.map((g,i)=>({label:g,data:D.note_je_klasse[g],borderColor:F[i],backgroundColor:F[i],spanGaps:true}))},options:o3});
new Chart(c4,{type:'bar',data:{labels:[...D.gruppen,'Alle'],datasets:[{data:[...D.r_je_gruppe,D.r_gesamt],backgroundColor:[...F.slice(0,D.gruppen.length),'#555']}]},options:o('Zusammenhang Forum und Note (r)','r')});
</script></body></html>
```

## Schritt 3: Deine Antwort unter dem Artefakt

Höchstens fünf Zeilen:

1. Was bei der Bereinigung passiert ist, in einem Satz
2. Drei Kernaussagen, jeweils mit Status: **Fakt** (im Code gerechnet) oder **Hypothese** (noch zu prüfen). Wenn die Korrelation insgesamt eine andere Richtung hat als in den Gruppen, ist das eine der Kernaussagen.

## Nicht tun

- Keine Zahl nennen, die nicht in der JSON-Zeile steht
- Nie schreiben, dass etwas zu etwas „führt“ oder etwas „bewirkt“. Ein Zusammenhang ist keine Ursache.
