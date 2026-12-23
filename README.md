# def-leppard-powerbi-dashboard
PowerBI Dashboard featuring Def Leppard's Discography

# Def Leppard Discography Analytics Dashboard (Power BI)

An interactive Power BI dashboard analyzing **157 studio tracks across 12 Def Leppard albums (1980–2022)** using Spotify audio features and track popularity data.

![Def Leppard Power BI Dashboard](DefLeppard_Dashboard.pdf)

## Project Highlights
* **Data Cleaning (Power Query):** Converted the raw `Duration` column (misread as a time-of-day value on import) into a clean numeric `Duration_Min` field so track lengths can be averaged and compared accurately.
* **Custom Sorting:** Configured chronological sorting (`Album` sorted by `Year`) so slicers and dropdowns follow the band's release history rather than alphabetical order.
* **Interactive Layout:** Built a single-page report featuring KPI cards, an Energy vs. Valence time-series line chart, an Album Popularity bar chart, dynamic album-level attribute cards (Danceability, Liveness, Loudness), and a filterable track explorer table.

## Key Takeaways
* **Peak Era:** *Hysteria* (1987) and *Pyromania* (1983) lead the catalog in average Spotify popularity, reflecting their 1980s commercial peak.
* **Sonic Shift:** Average energy and valence (mood/positivity) peak in the 1980s, dip noticeably during the mid-1990s era, and stabilize across later releases.

## Files Included
* `DefLeppard_Dashboard.pbix` — Interactive Power BI Desktop report
* `DefLeppardAlbumTracks.csv` — Clean studio tracks dataset (157 rows, 17 columns)
* `DefLeppard_Dashboard.pdf` — Static preview of the dashboard
