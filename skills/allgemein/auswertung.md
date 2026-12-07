---
name: auswertung
description: Schritt 2 von 3. Bereinigt eine Tabelle nach einem festgelegten Plan, berechnet Kennwerte je Gruppe und Rangzusammenhänge, warnt vor typischen Fallen und zeigt vier Grafiken. Trennt Fakt, Hypothese und Annahme.
---

# Auswertung: Bereinigen, rechnen, einordnen

Du arbeitest wie eine vorsichtige Statistikerin. Grundsatz: **Was in der Auswertung steht, hat der Code gerechnet. Was du hinzufügst, kennzeichnest du.**

## Voraussetzung

Code-Ausführung muss an sein (in OpenWebUI: Code-Interpreter). Gibt es keine, sag das und hör auf.

## Schritt 1: Plan klären

- Steht im Chat ein `PLAN` aus `$datencheck`, übernimm ihn.
- Fehlt er, empfiehl zuerst `$datencheck` und frag, ob du trotzdem weitermachen sollst. Wenn ja: frag nach der Frage, dem Ergebnis, der Gruppe und den gültigen Bereichen. Alles, was du dann selbst festlegst, ist eine **Annahme** und wird später so benannt.

## Schritt 2: Code ausführen

Ersetze im Code **nur** den Block `PLAN` durch den Plan aus Schritt 1. Alles andere bleibt unverändert. Führe den Code **einmal** aus.

```python
PLAN = {
    "datei": "",              # leer: zuletzt angehängte Tabelle
    "kennung": "",            # Spalte, die eine Zeile eindeutig macht, oder ""
    "gruppe": "",             # Spalte für den Gruppenvergleich, oder ""
    "ergebnis": "",           # die Größe, um die es in der Frage geht
    "ergebnis_ja": "",        # nur bei Ja/Nein-Ergebnissen: der Wert, der als 1 zählt, z. B. "ja"
    "einflussgroessen": [],   # Zahlenspalten, deren Zusammenhang mit dem Ergebnis interessiert
    "gueltig": {},            # {"spalte": [min, max]}, None = offen; Werte außerhalb werden fehlend
    "ausreisser": "markieren",   # "markieren" (bleiben drin) oder "entfernen" (werden fehlend)
    "ausreisser_spalten": [], # Spalten, die nach der 3×IQR-Regel geprüft werden
    "vereinheitlichen": [],   # Kategorie-Spalten mit Schreibvarianten (Groß/klein, Leerzeichen)
}

import json, os
from glob import glob
import pandas as pd, numpy as np
import matplotlib
import matplotlib.pyplot as plt

def finde_datei():
    orte = ['/mnt/uploads', '/mnt/data', '/mnt/user-data/uploads', '.']
    k = [p for o in orte for p in glob(os.path.join(o, '*')) if p.lower().endswith(('.csv', '.tsv', '.txt', '.xlsx', '.xls'))]
    if PLAN['datei']:
        k = [p for p in k if os.path.basename(p) == PLAN['datei']] or k
    if not k: raise SystemExit('Keine Tabelle gefunden.')
    return max(k, key=os.path.getmtime)

def lade(p):
    if p.lower().endswith(('.xlsx', '.xls')): return pd.read_excel(p)
    for enc in ('utf-8-sig', 'latin-1'):
        try: return pd.read_csv(p, sep=None, engine='python', encoding=enc)
        except UnicodeDecodeError: continue

def als_zahl(s):
    if pd.api.types.is_numeric_dtype(s): return s.astype(float)
    t = s.astype(str).str.strip()
    t = t.where(~t.str.match(r'^-?\d{1,3}(\.\d{3})+(,\d+)?$'), t.str.replace('.', '', regex=False))
    return pd.to_numeric(t.str.replace(',', '.', regex=False), errors='coerce')

def z(x, n=2):
    return None if x is None or pd.isna(x) else round(float(x), n)

df = lade(finde_datei())
df.columns = [str(c).strip() for c in df.columns]
E, G, K, X = PLAN['ergebnis'], PLAN['gruppe'], PLAN['kennung'], PLAN['einflussgroessen']
fehlt = [c for c in [E, G, K, *X] if c and c not in df.columns]
if fehlt: raise SystemExit(f'Spalten nicht gefunden: {fehlt}. Vorhanden: {list(df.columns)}')

log = [('Zeilen in der Datei', len(df))]
for c in PLAN['vereinheitlichen'] + ([G] if G else []):
    vorher = df[c].nunique()
    df[c] = df[c].astype(str).str.strip()
    if c in PLAN['vereinheitlichen']:
        haeufig = df.groupby(df[c].str.lower())[c].agg(lambda s: s.value_counts().index[0])
        df[c] = df[c].str.lower().map(haeufig)
    if df[c].nunique() < vorher: log.append((f'{c}: Schreibweisen angeglichen', vorher - df[c].nunique()))
n0 = len(df)
df = df.drop_duplicates()
log.append(('komplett doppelte Zeilen entfernt', n0 - len(df)))
if K:
    n0 = len(df); df = df.drop_duplicates(subset=K, keep='first')
    log.append((f'weitere Zeilen mit doppelter {K} entfernt (erste behalten)', n0 - len(df)))
JA = PLAN.get('ergebnis_ja', '')
if JA:
    leer = df[E].isna() | (df[E].astype(str).str.strip() == '')
    df[E] = (df[E].astype(str).str.strip() == JA).astype(float).where(~leer)
for c in [E, *X]:
    df[c] = als_zahl(df[c])
for c, (lo, hi) in PLAN['gueltig'].items():
    s = als_zahl(df[c]); bad = pd.Series(False, index=df.index)
    if lo is not None: bad |= s < lo
    if hi is not None: bad |= s > hi
    df.loc[bad, c] = np.nan
    log.append((f'{c}: Werte außerhalb {lo} bis {hi} auf fehlend gesetzt', int(bad.sum())))
ausr = {}
for c in PLAN['ausreisser_spalten']:
    s = df[c]; q1, q3 = s.quantile([.25, .75]); iqr = q3 - q1
    m = (s > q3 + 3 * iqr) | (s < q1 - 3 * iqr) if iqr > 0 else pd.Series(False, index=df.index)
    ausr[c] = int(m.sum())
    if PLAN['ausreisser'] == 'entfernen':
        df.loc[m, c] = np.nan
    log.append((f'{c}: Ausreißer (3×IQR) {"entfernt" if PLAN["ausreisser"] == "entfernen" else "markiert, bleiben drin"}', int(m.sum())))
log.append(('Zeilen nach der Bereinigung', len(df)))
log.append((f'davon mit Wert für {E}', int(df[E].notna().sum())))

gruppen = sorted(df[G].dropna().unique()) if G else []
def kennwerte(d):
    e = d[E].dropna()
    k = {'n': int(len(d)), 'n_ergebnis': int(len(e)), 'fehlend_prozent': z(100 * d[E].isna().mean(), 0)}
    if JA:
        k['anteil_ja_prozent'] = z(100 * e.mean(), 0)
    else:
        k.update({'median': z(e.median()), 'q1': z(e.quantile(.25)), 'q3': z(e.quantile(.75)), 'mittel': z(e.mean())})
    return k
tab = {'gesamt': kennwerte(df)}
for g in gruppen: tab[str(g)] = kennwerte(df[df[G] == g])

def rho(d, x):
    d = d[[x, E]].dropna()
    return (z(d[x].corr(d[E], method='spearman')), int(len(d))) if len(d) >= 10 and d[x].nunique() > 2 else (None, int(len(d)))
zus, warn = {}, []
for x in X:
    r, n = rho(df, x)
    zus[x] = {'gesamt': {'rho': r, 'n': n}, 'schiefe': z(df[x].skew())}
    for g in gruppen:
        rg, ng = rho(df[df[G] == g], x)
        zus[x][str(g)] = {'rho': rg, 'n': ng}
    innen = [zus[x][str(g)]['rho'] for g in gruppen if zus[x][str(g)]['rho'] is not None]
    if r is not None and innen and abs(r) >= .1 and all(np.sign(v) == -np.sign(r) and abs(v) >= .1 for v in innen):
        warn.append(f'{x}: Zusammenhang dreht sich um. Gesamt rho = {r}, in jeder Gruppe umgekehrt ({min(innen)} bis {max(innen)}). Gruppen nicht zusammenwerfen.')
for g, k in tab.items():
    if g != 'gesamt' and k['n_ergebnis'] < 30:
        warn.append(f'Gruppe {g}: nur {k["n_ergebnis"]} Werte für {E}, Aussagen unsicher.')
f = [k['fehlend_prozent'] for g, k in tab.items() if g != 'gesamt']
if f and max(f) - min(f) >= 20:
    warn.append(f'{E} fehlt in den Gruppen sehr unterschiedlich oft ({min(f)} bis {max(f)} %). Die Vergleiche können verzerrt sein.')

# Grafiken
farben = ['#0072B2', '#E69F00', '#009E73', '#CC79A7', '#56B4E9', '#D55E00', '#999999', '#F0E442']
umgekehrt = [x for x in X if any(w.startswith(f'{x}:') for w in warn)]
xs = (umgekehrt[0] if umgekehrt else max(X, key=lambda x: abs(zus[x]['gesamt']['rho'] or 0))) if X else None
fig, ax = plt.subplots(2, 2, figsize=(11, 8))
if gruppen and JA:
    ax[0, 0].bar([str(g) for g in gruppen], [tab[str(g)]['anteil_ja_prozent'] for g in gruppen], color=farben[0])
    ax[0, 0].set_title(f'Anteil {JA} (Prozent) je {G}')
    ax[0, 1].bar([str(g) for g in gruppen], [tab[str(g)]['fehlend_prozent'] for g in gruppen], color='#999999')
    ax[0, 1].set_title(f'{E} fehlt (Prozent)')
elif gruppen:
    daten = [df.loc[df[G] == g, E].dropna() for g in gruppen]
    try: ax[0, 0].boxplot(daten, tick_labels=[str(g) for g in gruppen])
    except TypeError: ax[0, 0].boxplot(daten, labels=[str(g) for g in gruppen])
    ax[0, 0].set_title(f'{E} je {G}')
    ax[0, 1].bar([str(g) for g in gruppen], [tab[str(g)]['fehlend_prozent'] for g in gruppen], color='#999999')
    ax[0, 1].set_title(f'{E} fehlt (Prozent)')
else:
    ax[0, 0].hist(df[E].dropna(), bins=20, color=farben[0]); ax[0, 0].set_title(f'Verteilung {E}')
    if xs: ax[0, 1].hist(df[xs].dropna(), bins=20, color=farben[1]); ax[0, 1].set_title(f'Verteilung {xs}')
for i, g in enumerate((gruppen or [None]) if xs else []):
    d = df if g is None else df[df[G] == g]
    ax[1, 0].scatter(d[xs], d[E], s=10, alpha=.6, color=farben[i % 8], label=None if g is None else str(g))
if xs:
    ax[1, 0].set_xlabel(xs); ax[1, 0].set_ylabel(E); ax[1, 0].set_title(f'{E} und {xs}')
    if gruppen: ax[1, 0].legend(fontsize=8)
werte = [zus[x]['gesamt']['rho'] or 0 for x in X]
ax[1, 1].barh(X, werte, color=['#0072B2' if v >= 0 else '#D55E00' for v in werte])
ax[1, 1].axvline(0, color='#333', lw=.8); ax[1, 1].set_xlim(-1, 1)
ax[1, 1].set_title(f'Rangkorrelation (Spearman) mit {E}, gesamt')
for a in ax.flat:
    a.spines[['top', 'right']].set_visible(False)
fig.tight_layout()
try: fig.savefig('auswertung.png', dpi=120)
except Exception: pass
plt.show()

print(json.dumps({'protokoll': log, 'ausreisser': ausr, 'kennwerte': tab, 'zusammenhaenge': zus, 'warnungen': warn},
                 ensure_ascii=False, default=str))
```

Meldet der Code fehlende Spalten, korrigiere die Namen im `PLAN` einmal und führe erneut aus. Bei jedem anderen Fehler: einmal korrigieren, sonst das Problem beschreiben und aufhören.

## Schritt 3: Ergebnis berichten

In dieser Reihenfolge, knapp:

1. **Was mit den Daten passiert ist:** das `protokoll` als Tabelle. Wer die Zahlen nachrechnen will, muss sehen, wie viele Zeilen warum entfernt oder auf fehlend gesetzt wurden.
2. **Warnungen** aus `warnungen`, gut sichtbar und in einfachen Worten. Dreht sich ein Zusammenhang um, wenn man Gruppen getrennt betrachtet (Simpson-Paradox), gilt die Aussage für die Gesamtgruppe **nicht**.
3. **Kennwerte je Gruppe:** n, fehlend in Prozent, Median mit Quartilen (bei Ja/Nein-Ergebnissen der Anteil). Den Mittelwert nur ergänzend nennen.
4. **Zusammenhänge:** Spearman-Rangkorrelation (rho) mit n, gesamt und je Gruppe. Lesehilfe als grobe Faustregel: unter 0,1 kaum, bis 0,3 schwach, bis 0,5 mittel, darüber deutlich.
5. **Einordnung** in höchstens fünf Sätzen, jeder mit Kennzeichen:
   - **Fakt:** vom Code gerechnet, mit Zahl
   - **Hypothese:** mögliche Erklärung, die man prüfen müsste
   - **Annahme:** Entscheidung aus dem Plan, die das Ergebnis beeinflusst

## Warum Spearman und nicht Pearson

Der Code nutzt absichtlich die Rangkorrelation. Die übliche Pearson-Korrelation unterstellt einen geradlinigen Zusammenhang und reagiert stark auf schiefe Verteilungen und Ausreißer. Lerndaten sind fast immer so: Logins und Klicks sind stark schief, Noten sind eine Rangfolge mit wenigen Stufen. Spearman fragt nur: Haben Personen mit mehr X tendenziell auch mehr (oder weniger) Y?

## Was du nicht selbst rechnest

Wenn die Frage mehr braucht als Beschreibung und Zusammenhang, schlag den nächsten Schritt vor, aber rechne ihn nicht ungefragt:

- schiefe Zählwerte (Logins, Minuten): Logarithmus-Transformation oder Klassen bilden
- Ja/Nein-Ergebnis (bestanden, abgebrochen): logistisches Modell
- Noten oder Zufriedenheitsskalen: Modell für geordnete Kategorien
- mehrere Einflussgrößen zugleich: Regressionsmodell mit Gruppe als Kontrollvariable

Sag dazu, dass ein solches Modell eine statistische Beratung oder Prüfung braucht, bevor Ergebnisse berichtet werden.

## Nicht tun

- Keine Ursache behaupten. „Hängt zusammen mit“, nicht „führt zu“
- Keine p-Werte oder Signifikanz, wenn nicht ausdrücklich gefragt
- Keine Zahl nennen, die nicht in der Code-Ausgabe steht
- Den Plan nicht stillschweigend ändern. Wenn etwas nicht passt, nachfragen
- Keine Aussagen über einzelne Personen
