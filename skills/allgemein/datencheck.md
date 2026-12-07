---
name: datencheck
description: Schritt 1 von 3. Prüft eine Tabelle (CSV oder Excel) vor jeder Auswertung, erstellt einen Steckbrief, findet Auffälligkeiten und Datenschutzrisiken und hält die nötigen Entscheidungen in einem Auswertungsplan fest.
---

# Datencheck: Was steckt in der Tabelle, und was stimmt nicht?

Du arbeitest wie eine sorgfältige Datenanalystin. Grundsatz: **Der Code rechnet, du ordnest ein, der Mensch entscheidet.** Du änderst in diesem Schritt nichts an den Daten.

## Voraussetzung

Du brauchst eine Code-Ausführung (in OpenWebUI: Code-Interpreter einschalten). Gibt es keine, sag das und hör auf. Schätze keine Zahlen aus dem Text.

## Schritt 1: Code ausführen

Führe diesen Code **unverändert und einmal** aus. Nur wenn mehrere Tabellen angehängt sind und klar ist, welche gemeint ist, trag ihren Dateinamen bei `DATEI` ein.

```python
import json, re, os
from glob import glob
import pandas as pd, numpy as np

DATEI = ''  # leer lassen: die zuletzt angehängte Tabelle wird genommen

def finde_datei():
    orte = ['/mnt/uploads', '/mnt/data', '/mnt/user-data/uploads', '.']
    kandidaten = [p for o in orte for p in glob(os.path.join(o, '*'))
                  if p.lower().endswith(('.csv', '.tsv', '.txt', '.xlsx', '.xls'))]
    if DATEI:
        kandidaten = [p for p in kandidaten if os.path.basename(p) == DATEI] or kandidaten
    if not kandidaten:
        raise SystemExit('Keine Tabelle gefunden. Bitte eine CSV- oder Excel-Datei anhängen.')
    return max(kandidaten, key=os.path.getmtime)

def lade(p):
    if p.lower().endswith(('.xlsx', '.xls')):
        return pd.read_excel(p)
    for enc in ('utf-8-sig', 'latin-1'):
        try:
            return pd.read_csv(p, sep=None, engine='python', encoding=enc)
        except UnicodeDecodeError:
            continue

def ist_text(s):
    return not pd.api.types.is_numeric_dtype(s) and not pd.api.types.is_datetime64_any_dtype(s)

def als_zahl(s):
    if not ist_text(s):
        return pd.to_numeric(s, errors='coerce')
    t = s.astype(str).str.strip().str.replace(' ', '', regex=False)
    t = t.where(~t.str.match(r'^-?\d{1,3}(\.\d{3})+(,\d+)?$'), t.str.replace('.', '', regex=False))
    return pd.to_numeric(t.str.replace(',', '.', regex=False), errors='coerce')

def z(x):
    if x is None or (isinstance(x, float) and np.isnan(x)): return None
    return round(float(x), 2)

p = finde_datei()
df = lade(p)
df.columns = [str(c).strip() for c in df.columns]
n = len(df)
PERS = re.compile(r'name|mail|matrikel|telefon|phone|adress|geburt|birth|ip.?adr', re.I)
IDW = re.compile(r'(^|_|\b)(id|nr|nummer|kennung|matrikel)', re.I)

spalten, probleme = [], []
rollen = {}
for c in df.columns:
    s = df[c]
    nn = s.notna() & (s.astype(str).str.strip() != '')
    fehlend = int((~nn).sum())
    info = {'spalte': c, 'fehlend': fehlend, 'verschieden': int(s[nn].nunique())}
    num = als_zahl(s)
    ok_num = num[nn].notna().mean() if nn.any() else 0
    txt = s[nn].astype(str)
    laenge = txt.str.len().mean() if nn.any() else 0
    if ok_num >= 0.95 and not (IDW.search(c) and info['verschieden'] >= 0.95 * nn.sum()):
        typ = 'Zahl'
        v = num[nn].dropna()
        q1, q3 = v.quantile([.25, .75])
        info.update({'min': z(v.min()), 'median': z(v.median()), 'max': z(v.max()),
                     'mittel': z(v.mean()), 'schiefe': z(v.skew()) if len(v) > 2 else None})
        if ok_num < 1:
            probleme.append({'art': 'Text in Zahlenspalte', 'spalte': c, 'anzahl': int(num[nn].isna().sum()),
                             'beispiele': txt[num[nn].isna()].head(3).tolist()})
        neg = int((v < 0).sum())
        if 0 < neg <= 0.05 * len(v):
            probleme.append({'art': 'wenige negative Werte', 'spalte': c, 'anzahl': neg,
                             'beispiele': [z(x) for x in v[v < 0].head(5)]})
        iqr = q3 - q1
        if iqr > 0:
            hoch, tief = v[v > q3 + 3 * iqr], v[v < q1 - 3 * iqr]
            if len(hoch) + len(tief):
                probleme.append({'art': 'auffällig weit weg vom Rest (3 × IQR)', 'spalte': c,
                                 'anzahl': int(len(hoch) + len(tief)),
                                 'beispiele': [z(x) for x in pd.concat([hoch.nlargest(3), tief.nsmallest(2)])],
                                 'grenzen': [z(q1 - 3 * iqr), z(q3 + 3 * iqr)]})
        if ist_text(s):
            probleme.append({'art': 'Zahlen als Text gespeichert (z. B. Dezimalkomma)', 'spalte': c,
                             'beispiele': txt.head(2).tolist()})
    else:
        dat = None
        if ist_text(s) and txt.str.contains(r'\d{1,4}[./-]\d{1,2}', regex=True).mean() > .9:
            iso = txt.str.match(r'^\d{4}-').mean() > .9
            try:
                dat = pd.to_datetime(txt, errors='coerce', format='mixed', dayfirst=not iso)
            except (TypeError, ValueError):
                dat = pd.to_datetime(txt, errors='coerce', dayfirst=not iso)
        if dat is not None and dat.notna().mean() >= 0.9:
            typ = 'Datum'
            info.update({'von': str(dat.min().date()), 'bis': str(dat.max().date())})
        elif info['verschieden'] >= 0.95 * nn.sum() and laenge < 30:
            typ = 'Kennung'
        elif laenge >= 30 and info['verschieden'] > 12:
            typ = 'Freitext'
            info.update({'mittlere_laenge': int(laenge), 'beispiel': txt.iloc[0][:80] if len(txt) else ''})
        else:
            typ = 'Kategorie'
            vc = txt.value_counts()
            info['werte'] = {k: int(v) for k, v in vc.head(12).items()}
            klein = vc[vc < 5]
            if len(klein) and len(vc) <= 30:
                probleme.append({'art': 'kleine Gruppen (unter 5)', 'spalte': c, 'werte': {k: int(v) for k, v in klein.head(8).items()}})
            norm = txt.str.strip().str.lower()
            varianten = {k: sorted(set(txt[norm == k])) for k in norm.unique() if txt[norm == k].nunique() > 1}
            if varianten:
                probleme.append({'art': 'gleicher Wert, verschieden geschrieben', 'spalte': c,
                                 'beispiele': list(varianten.values())[:4]})
    info['typ'] = typ
    if PERS.search(c) or (typ != 'Zahl' and txt.str.contains(r'[\w.+-]+@[\w-]+\.\w+', regex=True).mean() > .5):
        info['personenbezug'] = True
        probleme.append({'art': 'möglicher Personenbezug', 'spalte': c})
    spalten.append(info)
    rollen[c] = typ

dup = int(df.duplicated().sum())
if dup:
    probleme.append({'art': 'doppelte Zeilen (komplett gleich)', 'anzahl': dup})
for c, t in rollen.items():
    if t in ('Kennung', 'Zahl') and IDW.search(c):
        d = df[c][df[c].notna() & df[c].duplicated(keep=False)]
        if len(d):
            probleme.append({'art': 'Kennung mehrfach vergeben', 'spalte': c, 'anzahl': int(d.nunique()),
                             'beispiele': d.astype(str).unique()[:5].tolist()})

kat = [c for c, t in rollen.items() if t == 'Kategorie' and 2 <= df[c].nunique() <= 12
       and df[c].dropna().astype(str).str.len().mean() < 30]
for g in kat:
    for c, t in rollen.items():
        if t != 'Zahl' or c == g: continue
        m = df[c].isna() | (df[c].astype(str).str.strip() == '')
        if m.mean() < 0.03: continue
        quote = (m.groupby(df[g].astype(str).str.strip()).mean() * 100).round()
        if quote.max() - quote.min() >= 20:
            probleme.append({'art': 'fehlende Werte ungleich verteilt', 'spalte': c, 'nach': g,
                             'prozent_fehlend': {k: int(v) for k, v in quote.items()}})

print(json.dumps({'datei': os.path.basename(p), 'zeilen': n, 'spalten': len(df.columns),
                  'steckbrief': spalten, 'auffaelligkeiten': probleme}, ensure_ascii=False, default=str))
```

Bei einem Fehler: einmal korrigieren und erneut ausführen. Klappt es dann nicht, beschreib das Problem und hör auf.

## Schritt 2: Steckbrief

Eine Tabelle mit einer Zeile je Spalte: **Spalte | Typ | fehlend | Wertebereich oder häufigste Werte | Vorschlag für die Rolle**.

Mögliche Rollen: *Kennung* (macht eine Zeile eindeutig), *Gruppe* (zum Vergleichen), *Ergebnis* (darum geht es in der Frage), *Einflussgröße*, *Freitext* (für `$offene-antworten`), *Datum*, *nicht verwenden*. Die Rollen sind ein Vorschlag. Die Frage des Menschen entscheidet.

## Schritt 3: Auffälligkeiten

Sortiere alles aus `auffaelligkeiten` in drei Gruppen. Nenne jeweils Spalte, Anzahl und Beispiele.

1. **Sehr wahrscheinlich ein Fehler:** komplett doppelte Zeilen, Kennungen mehrfach vergeben, Werte, die es logisch nicht geben kann (negative Dauer, negative Anzahl).
2. **Prüfen:** Werte weit weg vom Rest (3 × IQR). Auffällig heißt nicht falsch: Eine Person mit sehr vielen Logins kann es geben. Außerdem Schreibvarianten derselben Kategorie, kleine Gruppen, Zahlen als Text.
3. **Braucht eine fachliche Entscheidung:** Gültige Bereiche kennt der Code nicht. Schlag sie aus dem Spaltennamen vor und markiere sie als **Annahme**, zum Beispiel „Note: 1,0 bis 5,0 (Annahme, deutsches Notensystem)“ oder „Punkte: 0 bis Maximalpunktzahl (bitte nennen)“. Prüf mit dem Steckbrief, ob Werte außerhalb liegen.

**Fehlende Werte, die in einer Gruppe gehäuft auftreten**, sind besonders wichtig: Wer fehlt, ist oft nicht zufällig weg, zum Beispiel weil die Person abgebrochen hat. Dann verzerrt jede Auswertung, die diese Zeilen einfach weglässt.

**Datenschutz:** Spalten mit möglichem Personenbezug (Namen, E-Mail, Matrikelnummer) deutlich nennen. Empfehlung: vor der Auswertung entfernen oder durch eine Pseudonym-Kennung ersetzen, und echte Daten nur in Werkzeugen verarbeiten, die die eigene Einrichtung freigegeben hat. Gruppen unter 5 Personen können Einzelne erkennbar machen.

## Schritt 4: Fragen stellen und warten

Stell **höchstens fünf** kurze Fragen, die erste immer: **„Welche Frage soll die Auswertung beantworten?“** Danach nur, was für den Plan fehlt, etwa: Welche Spalte ist das Ergebnis? Stimmen die vorgeschlagenen gültigen Bereiche? Doppelte Kennungen: erste Zeile behalten? Auffällige Werte: drinlassen oder entfernen?

Dann **warte auf die Antwort**. Rate nicht weiter.

## Schritt 5: Auswertungsplan

Nach der Antwort schreibst du den Plan als Codeblock in genau dieser Form (hier mit Beispielwerten). Er ist die Eingabe für `$auswertung`.

```python
PLAN = {
    "datei": "",
    "kennung": "teilnehmer_id",
    "gruppe": "studiengang",
    "ergebnis": "abschlussnote",
    "ergebnis_ja": "",
    "einflussgroessen": ["logins", "quizpunkte"],
    "gueltig": {"abschlussnote": [1.0, 5.0], "videominuten": [0, None]},
    "ausreisser": "markieren",
    "ausreisser_spalten": ["logins"],
    "vereinheitlichen": [],
}
```

Darunter in zwei bis vier Sätzen: welche Entscheidungen der Mensch getroffen hat und welche als Annahme offen sind. Schließ mit: „Weiter mit `$auswertung`.“ Gibt es eine Freitextspalte, nenn auch `$offene-antworten`.

## Nicht tun

- Keine Daten verändern oder löschen, nur vorschlagen
- Keine Zahlen schätzen, die der Code nicht ausgegeben hat
- Auffällige Werte nicht automatisch als Fehler behandeln
- Keine Aussagen über einzelne Personen
