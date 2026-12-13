# 🎧 Spotify Music Insights Dashboard

An interactive Power BI dashboard analyzing the most streamed Spotify songs: top tracks and artists, release-date trends, and the musical profile of each track.

## 📸 Dashboard Preview
![Spotify Dashboard Preview](assets/dashboard-screenshot.png)

## ⚡ Quick Highlights
- **945 tracks**, **489bn total streams**, **518M average streams per track**
- **The Weeknd** is the most streamed artist (~23.9bn streams including collaborations); **Blinding Lights** is the most streamed track (3.70bn streams)
- Tracks released in **January** account for the most streams (~96.7bn, about 20% of the total)
- Tracks released on **Fridays** account for ~48% of all streams
- ~58% of tracks are in **major** mode

> Note: the dataset has no daily listening data, so monthly and weekday views are based on each track's **release date**.

## 🧩 Dashboard Features
- Slicers for **Track**, **Release Date** range and **Artist**
- KPI cards: total streams, number of tracks, average streams
- Streams by release date (trend), tracks and streams by release month, streams by release weekday
- Track spotlight: release date, streams, mode and key
- Music profile: energy, speechiness and liveness percentages
- **Top 5 Most Streamed Tracks** with cover art, and a **Reset** button

## 📂 Dataset
- 953 tracks and 25 fields: track and artist, release date, Spotify/Apple/Deezer playlists and charts, streams, BPM, key, mode, danceability, valence, energy, acousticness, instrumentalness, liveness, speechiness, cover URL
- Source data loaded from Excel into Power BI

## 🚀 How to View
1. Clone or download this repository
2. Open the `.pbix` file in Power BI Desktop
3. Use the slicers on the report to explore tracks, artists and dates

## ⚙ Tools & Technologies
- Microsoft Power BI Desktop
- DAX (calculated Calendar table) and Power Query (data cleaning, date fields)
- Microsoft Excel (data source)

## 👤 Author
**Aradhana Gaur**  
📧 aradhana.gaur.in@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/aradhanagaur03)



























