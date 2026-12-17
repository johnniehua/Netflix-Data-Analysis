# 📊 Datenblatt – Netflix Data Analysis

## 1. Allgemeine Informationen

| Eigenschaft | Beschreibung |
|---|---|
| Datensatz | What Makes a Netflix Show a Hit? |
| Quelle | Kaggle |
| Umfang | 6.000 Titel |
| Anzahl der Variablen | 21 |
| Datentyp | Synthetischer Datensatz |
| Verwendungszweck | Explorative Datenanalyse und Datenvisualisierung |

**Datenquelle:** [Kaggle – What Makes a Netflix Show a Hit?](https://www.kaggle.com/datasets/vedauv/what-makes-a-netflix-show-a-hit-6000-titles)

## 2. Beschreibung der Variablen

Der Datensatz enthält 21 Variablen, die verschiedene Eigenschaften der Netflix-Titel beschreiben.

| Variable | Beschreibung |
|---|---|
| `title_id` | Eindeutige Identifikationsnummer des Titels |
| `title` | Name des Films, der Serie oder Dokumentation |
| `content_type` | Art des Inhalts (Film, Serie oder Dokumentation) |
| `genre` | Genre des Titels |
| `country_of_origin` | Herkunftsland der Produktion |
| `release_year` | Veröffentlichungsjahr |
| `release_month` | Veröffentlichungsmonat |
| `maturity_rating` | Altersfreigabe des Titels |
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
| `weeks_in_top10` | Anzahl der Wochen in den Top 10 |
| `top10_hit` | Gibt an, ob der Titel als Top-10-Hit eingestuft wurde (0 = Nein, 1 = Ja) |

## 3. Wichtige Variablen der Analyse

Für die Untersuchung des Erfolgs von Netflix-Titeln stehen insbesondere folgende Variablen im Mittelpunkt:

- **`genre`** – Zur Untersuchung der Erfolgsquoten verschiedener Genres.
- **`budget_musd`** – Zur Analyse des Zusammenhangs zwischen Produktionsbudget und Erfolg.
- **`imdb_rating`** – Zur Untersuchung der Bewertungen erfolgreicher und nicht erfolgreicher Titel.
- **`social_buzz_k`** – Zur Analyse des Zusammenhangs zwischen Social-Media-Aufmerksamkeit und Erfolg.
- **`views_28d_m`** – Zur Untersuchung der Aufrufzahlen.
- **`top10_hit`** – Zentrale Zielvariable zur Unterscheidung zwischen erfolgreichen und nicht erfolgreichen Titeln.

## 4. Ziel der Datennutzung

Ziel der Analyse ist es, mögliche statistische Zusammenhänge zwischen den Eigenschaften eines Netflix-Titels und seinem Erfolg in den Top 10 zu identifizieren.

Dabei werden verschiedene Methoden der explorativen Datenanalyse (EDA) sowie statistische Visualisierungen eingesetzt.

## 5. Hinweise zur Datenqualität und Interpretation

- Der Datensatz wird auf Kaggle als synthetisch beschrieben.
- Die enthaltenen Werte sind daher nicht als tatsächliche Netflix-Nutzungsdaten zu interpretieren.
- Korrelationen zeigen statistische Zusammenhänge, beweisen jedoch keine Ursache-Wirkungs-Beziehungen.
- Die Variable `weeks_in_top10` beschreibt eine bereits eingetretene Erfolgsdauer und ist deshalb bei der Untersuchung unabhängiger Erfolgsfaktoren gesondert zu betrachten.

## 6. Datenquelle und Lizenz

**Originalquelle:** [Kaggle – What Makes a Netflix Show a Hit? 6,000 Titles](https://www.kaggle.com/datasets/vedauv/what-makes-a-netflix-show-a-hit-6000-titles)

Informationen zu Lizenz, Herkunft und weiteren Details sind der Originalseite des Datensatzes zu entnehmen.