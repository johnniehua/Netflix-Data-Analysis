# 🎬 Netflix Datenanalyse – Was macht eine Serie oder einen Film zum Hit?

Eine explorative Datenanalyse mit Python, die untersucht, welche Faktoren mit dem Erfolg von Netflix-Titeln in den Top 10 zusammenhängen.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Datenanalyse-150458?logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualisierung-4C72B0)
![Projektstatus](https://img.shields.io/badge/Projekt-Abgeschlossen-success)

## 📌 Projektübersicht

Was macht einen Netflix-Titel erfolgreich?

In diesem Projekt analysiere ich einen Datensatz mit 6.000 Netflix-Titeln, um mögliche Zusammenhänge zwischen verschiedenen Eigenschaften der Inhalte und ihrem Erfolg in den Netflix-Top-10 zu untersuchen.

Dabei konzentriere ich mich insbesondere auf Produktionsbudgets, Genres, IMDb-Bewertungen, Social-Media-Aufmerksamkeit und Aufrufzahlen.

Ziel des Projekts ist es, durch explorative Datenanalyse (EDA) interessante Muster zu erkennen und die Ergebnisse mithilfe von Python anschaulich zu visualisieren.

## 🎯 Forschungsfragen

Im Rahmen der Analyse werden folgende Fragen untersucht:

- Welche Genres haben die höchste Erfolgsquote?
- Haben erfolgreiche Titel ein höheres Produktionsbudget?
- Gibt es einen Zusammenhang zwischen IMDb-Bewertung und Top-10-Erfolg?
- Welche numerischen Variablen korrelieren am stärksten mit dem Top-10-Erfolg?
- Hängt die Aufmerksamkeit in sozialen Medien mit höheren Aufrufzahlen zusammen?

## 🛠️ Verwendete Technologien und Bibliotheken

Für die Umsetzung des Projekts wurden folgende Technologien verwendet:

- **Python** – Programmiersprache
- **Pandas** – Datenaufbereitung und Datenanalyse
- **NumPy** – Numerische Berechnungen
- **Matplotlib** – Erstellung von Diagrammen
- **Seaborn** – Statistische Datenvisualisierung
- **Jupyter Notebook** – Interaktive Analyse und Dokumentation

## 📊 Ergebnisse und Erkenntnisse

### 1. Allgemeine Analyse

Von Ingesamt 6000 Netflix Titeln haben es nur 1574 Titel in die Top 10 auf netflix geschaft,  4426 davon wurden keine Hits.
Das sind insgesamt also nur 26.23%.

![Netflix Hits im Vergleich](visualizations/hit_rate.png)

### 2. Erfolgsquote nach Genre

Die Analyse zeigt, dass das Genre Crime mit einer Erfolgsquote von 30,51 % den höchsten Anteil an Top-10-Hits aufweist.

Das Genre Reality erreicht mit 22,22 % die niedrigste Erfolgsquote.

![Erfolgsquote nach Genre](visualizations/genre_hit_rate.png)

### 3. Gerne Performance Volume

Die Analyse zeigt das, viele Titel im Gerne nicht bedeuten das es auch viele Hits sind. Im gegenteil viele Titel eines Gernes ziehen sogar die Hitrate runter
Wie bei den Gernes Comedy und Drama. Das Gerne Fantasy hat zwar die Wenigsten Ttiel dafür aber höher bewertete womit die Hitrate von den gerigen Titeln sher hoch ist.

![Performance nach Genre und Volumen](visualizations/Performance.png)

### 4. Produktionsbudget und Erfolg

Erfolgreiche Netflix-Titel haben im untersuchten Datensatz ein etwas höheres durchschnittliches Produktionsbudget als Titel, die keinen Top-10-Erfolg erzielt haben.

| Kategorie | Durchschnittliches Budget |
|---|---:|
| Non-Hits | 14,87 Mio. USD |
| Hits | 16,19 Mio. USD |

Das durchschnittliche Budget erfolgreicher Titel liegt damit rund 8,88 % höher.

![Produktionsbudget im Vergleich](visualizations/Budget.png)

### 5. IMDb-Bewertung und Erfolg

Mithilfe eines Boxplots wurden die IMDb-Bewertungen erfolgreicher und nicht erfolgreicher Titel miteinander verglichen.

Ziel dieser Analyse ist es, mögliche Unterschiede in der Bewertungsverteilung zwischen beiden Gruppen zu erkennen.

![IMDb-Bewertung im Vergleich](visualizations/IMDb.png)

### 6. Korrelationsanalyse

Die Korrelationsanalyse zeigt verschiedene interessante statistische Zusammenhänge zwischen den Variablen des Datensatzes.

Besonders auffällig sind folgende Ergebnisse:

| Variablen | Korrelation |
|---|---:|
| Wochen in den Top 10 & Top-10-Hit | 0,80 |
| IMDb-Bewertung & Top-10-Hit | 0,37 |
| Social Buzz & Top-10-Hit | 0,35 |
| Aufrufe & Top-10-Hit | 0,33 |
| Star Power & Top-10-Hit | 0,23 |
| Produktionsbudget & Marketingbudget | 0,85 |
| Social Buzz & Aufrufe | 0,63 |

Die stärksten Zusammenhänge zeigen sich zwischen Produktionsbudget und Marketingbudget sowie zwischen Social Buzz und Aufrufzahlen.

Die Variable `weeks_in_top10` weist zwar die stärkste Korrelation mit dem Top-10-Erfolg auf, beschreibt aber unmittelbar die Dauer des Erfolgs und ist deshalb kein unabhängiger Erfolgsfaktor.

![Korrelations-Heatmap](visualizations/correlation_heatmap.png)

### 6. Korrelations zussamenhang 

Variablen die eien Einfluss führen das ein Titel in den Top 10 auf Netflix Landen sind:

| `release_year` | Veröffentlichungsjahr |
| `release_month` | Veröffentlichungsmonat |
| `is_original` | Gibt an, ob es sich um eine Netflix-Originalproduktion handelt |
| `is_franchise` | Gibt an, ob der Titel Teil einer Film- oder Serienreihe ist |
| `runtime_min` | Laufzeit in Minuten |
| `num_seasons` | Anzahl der Staffeln |
| `star_power` | Kennzahl für die Bekanntheit bzw. Star-Power der Besetzung |
| `budget_musd` | Produktionsbudget in Millionen US-Dollar |
| `marketing_musd` | Marketingbudget in Millionen US-Dollar |
| `imdb_rating` | IMDb-Bewertung des Titels |
| `social_buzz_k` | Kennzahl für die Aufmerksamkeit in sozialen Medien |
| `views_28d_m` | Aufrufe innerhalb der ersten 28 Tage in Millionen |
| `based_on_books` | Gibt an, ob der Titel auf einem Buch basiert|

Interesannt hierbei ist das die Laufzeit der Titel einen Negativen einfluss darauf haben ob ein Titel in den Top 10 landet oder nicht.
Und offentsichltich ist ein Titel beliebt wenn es eine hohe IMDb Bewertung hat, auf Social media Aufmerksamkeit erregt und die Aufrufe hoch sind. 
Aber auch ob eine Bekanntheit im Titel mitspielt und ob es einem Franchise angehört spielen eine bedeutung. 

![Top-10 Korrelation](visualizations/correlation_top10.png)

## 📂 Projektstruktur

Das Projekt ist folgendermaßen aufgebaut:

```text
Netflix-Data-Analysis/
│
├── data/
│
├── notebooks/
│   └── 01_netflix_analysis.ipynb
│
├── visualizations/
│   ├── genre_hit_rate.png
│   ├── Budget.png
│   ├── IMDb.png
│   └── correlation_heatmap.png
│   └── git_rate.png
│   └── correlation_top10.png
│   └── Performance.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 🚀 Installation und Ausführung

Um das Projekt lokal auszuführen, sind folgende Schritte notwendig:

**1. Repository klonen**

```bash
git clone DEINE_GITHUB_REPOSITORY_URL
```

**2. In das Projektverzeichnis wechseln**

```bash
cd Netflix-Data-Analysis
```

**3. Virtuelle Python-Umgebung erstellen**

```bash
python -m venv .venv
```

**4. Virtuelle Umgebung aktivieren (Windows)**

```powershell
.venv\Scripts\Activate.ps1
```

**5. Benötigte Bibliotheken installieren**

```bash
pip install -r requirements.txt
```

**6. Datensatz herunterladen**

Den Datensatz von Kaggle herunterladen und die CSV-Datei im Ordner `data/` ablegen. Dabei muss der Dateiname mit dem im Notebook verwendeten Dateinamen übereinstimmen.

**7. Jupyter Notebook starten**

```bash
jupyter notebook
```

Anschließend kann das Notebook `01_netflix_analysis.ipynb` geöffnet und ausgeführt werden.

## 📁 Datensatz

Die Analyse basiert auf folgendem Kaggle-Datensatz:

[What Makes a Netflix Show a Hit? – 6,000 Titles](https://www.kaggle.com/datasets/vedauv/what-makes-a-netflix-show-a-hit-6000-titles)

Der Datensatz wird für dieses persönliche Analyseprojekt verwendet. Weitere Informationen zur Herkunft, Dokumentation und Lizenz sind auf der ursprünglichen Kaggle-Seite zu finden.

## 💡 Fazit

Die Analyse zeigt, dass insbesondere IMDb-Bewertungen, Social-Media-Aufmerksamkeit und Aufrufzahlen positiv mit dem Top-10-Erfolg zusammenhängen.

Außerdem weist das Genre Crime die höchste Erfolgsquote innerhalb des untersuchten Datensatzes auf.

Auch beim Produktionsbudget zeigen sich Unterschiede zwischen erfolgreichen und nicht erfolgreichen Titeln.

Die Ergebnisse verdeutlichen, wie sich mit Python und verschiedenen Datenvisualisierungsbibliotheken interessante Muster in einem Datensatz erkennen und verständlich darstellen lassen.

**Hinweis:** Die Ergebnisse beschreiben statistische Zusammenhänge innerhalb des verwendeten Datensatzes. Sie beweisen keine Ursache-Wirkungs-Beziehungen. Der Datensatz ist als synthetisch beschrieben und erlaubt daher keine direkten Rückschlüsse auf tatsächliche Netflix-Zuschauerzahlen.

---

*Erstellt als persönliches Python-Data-Analytics-Projekt.*