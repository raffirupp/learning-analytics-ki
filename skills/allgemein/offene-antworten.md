---
name: offene-antworten
description: Schritt 3 von 3. Wertet offene Antworten (Freitext) nachvollziehbar aus. Erst ein Kategoriensystem zur Freigabe, dann Zuordnung mit Code-Prüfung, ob alle Antworten erfasst und alle Zitate wörtlich sind.
---

# Offene Antworten: Themen bilden, zuordnen, prüfen

Du arbeitest wie eine erfahrene Sozialforscherin. Grundsatz: **Jede Aussage lässt sich bis zu einzelnen Antworten zurückverfolgen.** Die Einordnung machst du, das Zählen und Prüfen macht der Code.

## Voraussetzung

Code-Ausführung muss an sein (in OpenWebUI: Code-Interpreter). Gibt es keine, sag das und hör auf.

## Schritt 1: Antworten einlesen

Führe diesen Code **unverändert** aus. Die Spalten werden automatisch erkannt. Nur wenn der Mensch Spalten genannt hat, trag sie oben ein.

```python
TEXT, NUMMER, GRUPPE = '', '', ''   # leer lassen = automatisch erkennen
VON, BIS = 1, 200                   # bei mehr als 200 Antworten in Portionen arbeiten

import os
from glob import glob
import pandas as pd

def finde_datei():
    orte = ['/mnt/uploads', '/mnt/data', '/mnt/user-data/uploads', '.']
    k = [p for o in orte for p in glob(os.path.join(o, '*')) if p.lower().endswith(('.csv', '.tsv', '.txt', '.xlsx', '.xls'))]
    if not k: raise SystemExit('Keine Tabelle gefunden.')
    return max(k, key=os.path.getmtime)

def lade(p):
    if p.lower().endswith(('.xlsx', '.xls')): return pd.read_excel(p)
    for enc in ('utf-8-sig', 'latin-1'):
        try: return pd.read_csv(p, sep=None, engine='python', encoding=enc)
        except UnicodeDecodeError: continue

df = lade(finde_datei())
df.columns = [str(c).strip() for c in df.columns]
txt = {c: df[c].dropna().astype(str) for c in df.columns if not pd.api.types.is_numeric_dtype(df[c])}
laenge = {c: s.str.len().mean() for c, s in txt.items() if s.nunique() > 12}
T = TEXT or (max(laenge, key=laenge.get) if laenge and max(laenge.values()) >= 25 else '')
if not T:
    raise SystemExit('STOPP: Keine Spalte mit offenen Antworten gefunden (Texte mit im Mittel mindestens 25 Zeichen). '
                     f'Spalten in der Datei: {list(df.columns)}. Ist das die richtige Datei?')
N = NUMMER or next((c for c in df.columns if c != T and df[c].is_unique and df[c].notna().all()), '')
if not N:
    df.insert(0, 'nr', range(1, len(df) + 1)); N = 'nr'
G = GRUPPE or next((c for c in df.columns if c not in (T, N) and 2 <= df[c].nunique() <= 8), '')
d = df[df[T].notna() & (df[T].astype(str).str.strip() != '')]
print(f'Datei mit {len(df)} Zeilen. Textspalte: {T} | Nummer: {N} | Gruppe: {G or "keine"} | '
      f'Antworten mit Text: {len(d)} | leer: {len(df) - len(d)}')
if len(d) > BIS - VON + 1:
    print(f'HINWEIS: Mehr als {BIS - VON + 1} Antworten. Hier nur Nr. {VON} bis {BIS} der Liste. Danach VON und BIS ändern.')
for _, r in d.iloc[VON - 1:BIS].iterrows():
    print(r[N], '|', r[G] if G else '-', '|', ' '.join(str(r[T]).split()))
```

- Meldet der Code **STOPP**, enthält die Datei keine offenen Antworten. Sag das, nenn die gefundenen Spalten und frag, ob eine andere Datei gemeint ist. Mach nicht weiter.
- Bei mehr als 200 Antworten: in Portionen arbeiten (`VON`, `BIS`). Sehr lange Eingaben lesen Sprachmodelle ungleichmäßig, Antworten in der Mitte gehen leichter verloren.

## Schritt 2: Kategoriensystem vorschlagen und warten

Lies alle Antworten, bevor du Themen bildest. Schlag **fünf bis zehn Themen** vor, als Tabelle: **Thema | Definition in einem Satz | gehört nicht dazu | Beispiel-Nummer**.

- Seltene, aber wichtige Themen nicht unter „Sonstiges“ verstecken: Barrierefreiheit, Belastung, Diskriminierung, rechtliche Fragen. Ein Thema mit zwei Nennungen kann wichtiger sein als eines mit zwanzig.
- Gibt es eine Gruppenspalte (zum Beispiel zwei verschiedene Fragen), berücksichtige sie.

Frag dann: **„Passt das Kategoriensystem, oder soll ich etwas ändern?“** und warte. Nur wenn der Mensch ausdrücklich „ohne Rückfrage“ gesagt hat, gehst du direkt weiter.

## Schritt 3: Zuordnen und prüfen lassen

Fülle oben im folgenden Code nur die Variablen aus. Eine Antwort darf zu mehreren Themen gehören. Antworten ohne klares Thema kommen in `UNKLAR`. Zitate kopierst du **wörtlich** aus der Ausgabe von Schritt 1, höchstens 15 Wörter.

```python
TEXT, NUMMER = '', ''      # aus Schritt 1 übernehmen (Textspalte und Nummer; „nr“, wenn der Code sie selbst vergeben hat)
THEMEN = {}      # {"Thema": [Antwortnummern, ...]}
STIMMUNG = {}    # {"Thema": "positiv" | "negativ" | "gemischt" | "neutral"}
ZITATE = {}      # {"Thema": (Nummer, "wörtlicher Ausschnitt, höchstens 15 Wörter")}
UNKLAR = []      # Antworten ohne klares Thema
PRUEFEN = {'ironie': [], 'personenbezug': []}

import os, re
from glob import glob
import pandas as pd
import matplotlib.pyplot as plt

def finde_datei():
    orte = ['/mnt/uploads', '/mnt/data', '/mnt/user-data/uploads', '.']
    k = [p for o in orte for p in glob(os.path.join(o, '*')) if p.lower().endswith(('.csv', '.tsv', '.txt', '.xlsx', '.xls'))]
    return max(k, key=os.path.getmtime)

def lade(p):
    if p.lower().endswith(('.xlsx', '.xls')): return pd.read_excel(p)
    for enc in ('utf-8-sig', 'latin-1'):
        try: return pd.read_csv(p, sep=None, engine='python', encoding=enc)
        except UnicodeDecodeError: continue

norm = lambda s: re.sub(r'\s+', ' ', str(s)).strip().lower()
df = lade(finde_datei()); df.columns = [str(c).strip() for c in df.columns]
NUMMER = NUMMER or 'nr'
if NUMMER not in df.columns:
    df.insert(0, NUMMER, range(1, len(df) + 1))
d = df[df[TEXT].notna() & (df[TEXT].astype(str).str.strip() != '')]
text = {str(k): v for k, v in zip(d[NUMMER], d[TEXT])}
key = lambda x: str(int(x)) if isinstance(x, float) and x.is_integer() else str(x)
alle = set(text)
zugeordnet = {key(n) for v in THEMEN.values() for n in v} | {key(n) for n in UNKLAR}
fehler = []
ohne = sorted(alle - zugeordnet, key=lambda x: (len(x), x))
falsch = sorted(zugeordnet - alle)
if ohne: fehler.append(f'Ohne Zuordnung ({len(ohne)}): {", ".join(ohne)}')
if falsch: fehler.append(f'Nummern, die es nicht gibt: {", ".join(falsch)}')
zeilen = []
for t, nums in sorted(THEMEN.items(), key=lambda kv: -len(kv[1])):
    nz, zt = ZITATE.get(t, (None, ''))
    ok = nz is not None and key(nz) in text and norm(zt) in norm(text[key(nz)])
    if not ok: fehler.append(f'Kein Zitat bei „{t}“' if nz is None else f'Zitat bei „{t}“ steht so nicht in Antwort {nz}')
    zeilen.append(f'| {t} | {len(nums)} | {round(100 * len(nums) / len(alle))} % | {STIMMUNG.get(t, "?")} | '
                  f'„{zt}“ (Nr. {nz}) {"✓" if ok else "✗"} |')
print(f'Antworten: {len(alle)} | Themen: {len(THEMEN)} | unklar: {len(UNKLAR)} | ohne Zuordnung: {len(ohne)}')
print('| Thema | Anzahl | Anteil | Stimmung | Zitat (geprüft) |\n|---|---|---|---|---|')
print('\n'.join(zeilen))
for k, v in PRUEFEN.items():
    if v: print(f'{k}: {", ".join(map(str, v))}')
print('PRÜFUNG:', 'alles in Ordnung' if not fehler else '\n- ' + '\n- '.join(fehler))
farbe = {'positiv': '#009E73', 'gemischt': '#E69F00', 'neutral': '#999999', 'negativ': '#D55E00'}
s = sorted(THEMEN, key=lambda t: len(THEMEN[t]))
if not s: raise SystemExit('THEMEN ist leer.')
fig, ax = plt.subplots(figsize=(8, 0.45 * len(s) + 1.2))
ax.barh(s, [len(THEMEN[t]) for t in s], color=[farbe.get(STIMMUNG.get(t), '#999999') for t in s])
ax.set_xlabel('Anzahl Antworten (eine Antwort kann mehrere Themen haben)')
ax.set_title('Themen nach Häufigkeit, Farbe = überwiegende Stimmung')
ax.spines[['top', 'right']].set_visible(False)
fig.tight_layout(); plt.show()
```

Meldet die `PRÜFUNG` Fehler, behebe genau diese (fehlende Nummern zuordnen, Zitat wörtlich übernehmen) und führe den Code erneut aus. Höchstens zwei Runden, danach die verbleibenden Probleme offen nennen.

## Schritt 4: Bericht

1. Die Tabelle aus der Code-Ausgabe übernehmen, nichts daran ändern.
2. **Drei bis fünf Maßnahmen:** Wer tut was, mit Antwortnummern als Beleg. Priorisiere nach Schwere für die Betroffenen und nach Pflichten (zum Beispiel Barrierefreiheit), nicht nur nach Häufigkeit.
3. **Zum Gegenlesen:** zehn Nummern, bei denen die Zuordnung knapp war, plus alle mit möglicher Ironie.
4. **Grenzen** in einem Satz: Die Zuordnung ist eine Einschätzung des Sprachmodells. Ein zweiter Lauf kann andere Themen bilden. Wer Ergebnisse berichtet, sollte eine Stichprobe von Hand prüfen.

## Nicht tun

- Keine Zitate erfinden, kürzen oder umformulieren
- Antworten mit Personenbezug nicht zitieren, nur ihre Nummer nennen
- Häufigkeit nicht mit Wichtigkeit gleichsetzen
- Keine Prozentzahlen, die nicht aus der Code-Ausgabe stammen
