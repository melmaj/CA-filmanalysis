# Film Color Analysis

Dieses Projekt stellt eine reproduzierbare Pipeline zur Verfügung, um Farbprofile von Filmen 
zu extrahieren und zu analysieren. Ziel ist es, Unterschiede zwischen Filmgenres 
(z. B. Horror vs. RomCom) sichtbar und messbar zu machen.

## Features
- **Frame-Extraktion** mit `ffmpeg` (Standard: 1 Frame pro Sekunde)
- **Movie Barcode**: Visualisierung des Farbverlaufs eines Films
- **RGB & HSV-Histogramme** (pro Film und aggregiert)
- **Dominante Farbpaletten** via k-Means-Clustering
- **Deskriptive Statistiken** (Helligkeit, Sättigung, Farbton) pro Film und pro Genre
- Export von **PNG-Figuren** und **CSV-Tabellen**

## Projektstruktur
```
projekt_root/
├── data/
│   ├── horror/
│   │   └── film1.mp4
│   └── romcom/
│       └── film2.mp4
│
├── outputs/
│   ├── frames/      # extrahierte Einzelbilder
│   ├── figures/     # Movie-Barcodes, Histogramme, Farbpaletten
│   └── tables/      # CSV-Tabellen mit Statistiken
│
├── FilmColorAnalysis.ipynb
├── requirements.txt
└── README.md
```

## Installation
1. **ffmpeg** installieren und sicherstellen, dass es im PATH liegt:
   ```bash
   ffmpeg -version
   ```
   - macOS: `brew install ffmpeg`
   - Ubuntu/Debian: `sudo apt-get install ffmpeg`
   - Windows (Chocolatey): `choco install ffmpeg`

2. (Optional) Virtuelle Umgebung erstellen und aktivieren:
   ```bash
   python -m venv .venv
   source .venv/bin/activate    # Linux/Mac
   .venv\Scripts\activate     # Windows
   ```

3. Abhängigkeiten installieren:
   ```bash
   pip install -r requirements.txt
   ```

## Nutzung
1. Filme nach Genre sortiert in `data/<genre>/` ablegen (z. B. `data/horror/nosferatu.mp4`).
2. `FilmColorAnalysis.ipynb` öffnen (Jupyter/VS Code).
3. Parameter im ersten Code-Block anpassen (z. B. `FPS`, `K_COLORS`).
4. Zellen der Reihe nach ausführen. Ergebnisse erscheinen in `outputs/`.

## Outputs
- **Figures** (`outputs/figures/<genre>/<film>/`): `barcode.png`, `histograms.png`, `dominant_colors.png`
- **Tables** (`outputs/tables/`): `film_level_stats.csv`, `genre_stats.csv`
