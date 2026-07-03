# 🎬 Anime Analytics Dashboard

An interactive Streamlit dashboard that turns **messy, scraped MyAnimeList title strings**
into a clean, structured dataset — then visualizes it: top-ranked titles, score vs.
episode-count relationships, popularity (member count), and airing-duration trends.

## The problem

Raw scraped data looked like this:

```
"Fullmetal Alchemist: BrotherhoodTV (64 eps)Apr 2009 - Jul 20103,218,472 membersManga StoreVolume 1€4.58Preview"
```

One string, no delimiters, multiple fields glued together (name, type, episode count,
airing dates, member count, and even store ad text).

## The solution

A regex-based feature-extraction pipeline pulls out:
- **Name** — clean anime title
- **Type** — TV / Movie / OVA / ONA / Special
- **Episodes** — episode count
- **Start Year / Total Months** — parsed airing window
- **Members** — popularity metric

...which then powers a Plotly + Streamlit dashboard with filters, KPI cards, and
four analytical views (Rankings, Score Analysis, Popularity, Airing Trends).

## Run it locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Stack

Python · pandas · regex · Streamlit · Plotly

## Data

`anime.csv` — top-ranked anime scraped from MyAnimeList.
