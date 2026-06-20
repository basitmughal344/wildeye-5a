# WildEye-5: A Multi-Class Wildlife Detection Dataset

WildEye-5 is an object detection dataset for **five European forest wildlife species**, constructed from open-source video footage. It is designed as a benchmark for wildlife monitoring research, particularly for species underrepresented in existing computer vision datasets.

This dataset was introduced in the paper:

> **WildEye-5: A Multi-Class Wildlife Dataset for European Forest Species Detection**  
> Abdul Basit Mughal et al. — *Discovery Science 2026*

---

## Dataset Overview

| Property | Value |
|---|---|
| Classes | 5 (Wolf, Fox, Bear, Wild Boar, Deer) |
| Total images | 36,132 |
| Total annotations | 43,467 bounding boxes |
| Annotation format | YOLO (normalized x\_center y\_center width height) |
| Train split | 25,294 images |
| Val split | 5,422 images |
| Test split | 5,416 images |
| Split strategy | 70 / 15 / 15 — stratified by class, grouped by source video to prevent frame-level data leakage |

---

## Repository Contents

```
wildeye-5/
├── README.md
├── data.yaml                  # YOLO dataset configuration
├── Manifest_dataset.csv       # Per-frame metadata (source, split, bbox coordinates)
└── labels/
    ├── classes.txt            # Class index → name mapping
    ├── train/                 # 25,294 YOLO .txt annotation files
    ├── val/                   # 5,422 YOLO .txt annotation files
    └── test/                  # 5,416 YOLO .txt annotation files
```

> **Note:** Images are not included in this repository to respect the terms of source platforms. All source URLs are listed in `Manifest_dataset.csv` so images can be re-downloaded from their original locations.

---

## Classes

| ID | Class | Description |
|---|---|---|
| 0 | Wolf | All wolf species and subspecies |
| 1 | Fox | All fox species and subspecies |
| 2 | Bear | All bear species and subspecies |
| 3 | Wild Boar | All wild boar species and subspecies |
| 4 | Deer | All deer species and subspecies |

---

## Annotation Format

Each `.txt` file in `labels/` follows the standard YOLO format:

```
<class_id> <x_center> <y_center> <width> <height>
```

All coordinates are normalized to [0, 1] relative to image width and height.

---

## Manifest File

`Manifest_dataset.csv` contains one row per annotated frame with the following columns:

| Column | Description |
|---|---|
| `animal` | Species name |
| `class_id` | YOLO class index (0–4) |
| `frame_filename` | Image filename |
| `source_type` | Platform the video was sourced from |
| `youtube_url` | Direct URL to the source video |
| `video_id` | Video identifier |
| `timestamp_ms` | Frame timestamp in milliseconds |
| `annotation_index` | Bounding box index within the frame |
| `x_center`, `y_center`, `width`, `height` | Normalized YOLO coordinates |
| `split` | Dataset split (train / val / test) |

---

## Dataset Figures

| Figure | Description |
|---|---|
| ![Class Distribution](figures/1.png) | **Class Distribution** — Number of images per class across the full dataset |
| ![Bounding Box Size Analysis](figures/2.png) | **Bounding Box Size Analysis** — Distribution of bounding box width, height, and area relative to frame size |
| ![BBox Width vs Height](figures/3.png) | **Bounding Box Width vs Height** — Scatter plot per class showing aspect ratio diversity |
| ![Train/Val/Test Split](figures/9.png) | **Train / Val / Test Split** — Image and annotation counts per class across all three splits |
| ![Spatial Heatmap per Class](figures/5_spatial_heatmap_per_class.png) | **Spatial Heatmap per Class** — Where animals appear in the frame, per species |
| ![Spatial Heatmap All](figures/5a_spatial_heatmap_all.png) | **Spatial Heatmap (All Classes)** — Combined spatial distribution of all annotations |

---

## Data Sources

Frames were extracted from open-source wildlife videos across multiple platforms. All source URLs are available in `Manifest_dataset.csv`.

| Source | Frames | Notes |
|---|---|---|
| YouTube | 39,466 | Open-access wildlife footage |
| Pexels | 1,912 | Free-to-use video platform (Pexels License) |
| Bilibili | 1,466 | Open-access wildlife footage |
| TrailCam.org | 448 | Open trail camera recordings |
| Zenodo | 103 | Open research datasets |
| Wikimedia Commons | 45 | Creative Commons licensed media |

### Pexels Video Attribution

The example frames shown in the paper are taken from the following open-source Pexels videos. These videos are freely available under the [Pexels License](https://www.pexels.com/license/) and are credited here as required:

- **Wolf** — Video di Nicky Pe da Pexels:  
  https://www.pexels.com/it-it/video/foresta-lupo-pericoloso-predatore-27015463/

- **Bear** — Video by Declan Conor from Pexels:  
  https://www.pexels.com/video/a-black-bear-is-standing-in-the-grass-near-some-trees-27033614/

- **Bear** — Video by Luke Miller from Pexels:  
  https://www.pexels.com/video/a-black-bear-is-walking-on-the-side-of-the-road-27791476/

---

## Citation

If you use WildEye-5 in your research, please cite:

```bibtex
@inproceedings{mughal2026wildeye5,
  title     = {WildEye-5: A Multi-Class Wildlife Dataset for European Forest Species Detection},
  author    = {Mughal, Abdul Basit and others},
  booktitle = {Discovery Science 2026},
  year      = {2026}
}
```

---

## License

The annotations and manifest file in this repository are released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.  
Source videos retain their original licenses from their respective platforms.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)
