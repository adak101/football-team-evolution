# ⚽ Football Team Evolution — Graph-Based Squad Analytics

A data pipeline and visualization tool that studies how football squad compositions evolve over time. Player line-ups are scraped across 20 seasons, modeled as graphs (players as nodes, on-pitch partnerships as edges), and analyzed with custom dynamic-scoring metrics to quantify how much a team changes from one season to the next.

## ✨ Features

- **End-to-end data pipeline** — from web scraping to structured data to graph models to visualization
- **Selenium web scraper** — collects ~5,000 match records from dynamic web pages using explicit waits for reliable extraction
- **Graph modeling** — each season represented as a weighted graph (edge weight = matches a pair played together)
- **Dynamic Score analysis** — V-Score (player turnover) and E-Score (partnership turnover) quantify season-to-season change
- **Interactive visualization** — Java UI with graph rendering, a live statistics panel, and 20-year timeline charts

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|--------------|
| Scraping & data | **Python 3.11**, **Selenium** (Firefox WebDriver, WebDriverWait / expected conditions) |
| Graph analysis | **NetworkX** |
| Visualization | **Java 11**, GraphStream, JFreeChart, Gson |
| Build | Maven |

## 📊 Dataset

- **Clubs:** 5 La Liga teams (Athletic Bilbao, Atlético Madrid, FC Barcelona, Real Madrid, Villarreal CF)
- **Timespan:** 20 seasons (2005–2025)
- **Scale:** ~5,000 matches scraped → 100 season graphs (5 clubs × 20 seasons)

## ⚙️ How It Works

1. **Scrape** (`src/python/football_teams_scrapper.py`) — Selenium collects match line-ups, handling dynamic content and pagination, and writes raw JSON.
2. **Format** (`format_converter.py`) — normalizes raw data into a clean intermediate format.
3. **Build graphs** (`graph_builder.py`) — constructs a weighted co-appearance graph per club per season with NetworkX.
4. **Score** (`dynamic_score_calculator.py`) — computes V-Score and E-Score between consecutive seasons.
5. **Visualize** (`visualization/`) — Java application renders graphs, statistics and timeline charts.

### Dynamic Score Metrics

**V-Score** (player changes) and **E-Score** (partnership changes) are both computed as the symmetric difference over the union between two consecutive seasons:

```
V-Score = |V_{t+1} △ V_t| / |V_{t+1} ∪ V_t|
E-Score = |E_{t+1} △ E_t| / |E_{t+1} ∪ E_t|
```

A score near 0 means the squad/partnerships stayed stable; near 1 means almost everything changed.

## 🚀 Quick Start

**Prerequisites:** Python 3.7+, Java 11+, Maven 3.6+, and Firefox (for the Selenium scraper).

```bash
# 1. Clone
git clone https://github.com/adak101/football-team-evolution.git
cd football-team-evolution

# 2. Python dependencies (scraping + analysis)
pip install -r requirements.txt

# 3. Run the visualization
cd visualization
mvn clean install
mvn exec:java
```

The repository already ships with the generated graphs and dynamic scores, so you can run the visualization directly. To regenerate data from scratch, run the Python pipeline in `src/python/` in order (scraper → formatter → graph builder → score calculator).

## 📂 Project Structure

```
football-team-evolution/
├── src/python/
│   ├── football_teams_scrapper.py   # Selenium scraper
│   ├── format_converter.py          # Data normalization
│   ├── graph_builder.py             # Graph construction (NetworkX)
│   └── dynamic_score_calculator.py  # V-Score / E-Score
├── visualization/                   # Java UI (GraphStream, JFreeChart)
├── graphs/                          # 100 generated season graphs
├── dynamic_scores/                  # Computed score JSON files
└── requirements.txt
```

## 👤 Author

**Adam Waśko** — [github.com/adak101](https://github.com/adak101) · [linkedin.com/in/adam-wasko](https://linkedin.com/in/adam-wasko)

Originally developed as a university course project at Cardinal Stefan Wyszyński University (UKSW), Warsaw. I was responsible for the full implementation — the Selenium scraping pipeline, the graph analytics, and the Java visualization.