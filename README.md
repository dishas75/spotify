# 🎵 Spotify 2023 — Analytics Dashboard

> *What does 489 billion streams actually look like? Not in numbers. In patterns.*


## 🎯 What This Is

A full analytics dashboard built in Power BI on the Spotify 2023 dataset — designed to go beyond basic charts and actually tell the story of what makes a song stream a billion times.

Most dashboards show you numbers. This one shows you patterns.

---

## 🔍 Key Insights

- 🎵 **Blinding Lights** is the most streamed song — by a mile
- 😢 **60% of top streamed songs are in Minor key** — we love sad music
- ⚡ Songs got **more energetic post-2010** but measurably **less happy**
- 🎯 The **BPM sweet spot is 90–130** — almost every chart-topper lives there
- 📅 **When** you release matters — certain months consistently outperform others

---

## 📊 Charts & Visuals

| Chart | Type | Insight |
|---|---|---|
| **Tonight's Headliner** | KPI Card | Most streamed song, updates with every filter |
| **Vibe Check** | Gauge rings | Avg Danceability, Energy, Valence |
| **Chart-Toppers** | Lollipop chart | Top tracks by total streams |
| **Music DNA Map** | Scatter plot | Danceability vs Energy across all tracks |
| **Sound of the Decades** | Line chart | How audio features evolved over years |
| **The Tempo Sweet Spot** | Histogram | BPM distribution weighted by streams |
| **Major vs Minor** | Donut chart | Stream share by musical mode |
| **Streams Over Time** | Area chart | Streaming growth across release years |
| **Best Time to Drop** | Column chart | Streams by release month |

---

## 🎨 Design Theme — "After Midnight"

Ditched the default Spotify green clone everyone builds. Went full late-night concert aesthetic instead.

| Role | Colour |
|---|---|
| Background | `#0A0A0F` Deep charcoal |
| Card background | `#12112A` Dark navy |
| Primary accent | `#F59E0B` Gold |
| Secondary | `#8B5CF6` Violet |
| Pop accent | `#EC4899` Pink |

---

## 🗂️ Dataset

- **Source:** [Spotify 2023 Dataset — Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023)
- **Records:** 953 tracks
- **Features:** Streams, BPM, danceability, energy, valence, key, mode, platform playlist counts, release date

---

## 🛠️ Tools Used

- **Power BI Desktop** — dashboard & visualizations
- **Power Query** — data cleaning & transformation
- **DAX** — custom measures (Avg Danceability, Most Streamed Song, etc.)
- **AppSource visuals** — Lollipop Chart (Nova Silva), Histogram

---

## 📁 Files

```
├── spotify-dashboard.pbix       # Power BI file
├── spotify-2023.csv             # Dataset
├── dashboard-preview.png        # Dashboard screenshot
└── README.md
```

---

## 🚀 How to Use

1. Clone this repo
2. Open `spotify-dashboard.pbix` in Power BI Desktop
3. If data doesn't load, go to **Transform Data** → update the CSV file path
4. Explore using the slicers — Mode, Released Year, Artist, Track Name

---

*Data doesn't have to be boring. It just needs the right stage.* 🎤
