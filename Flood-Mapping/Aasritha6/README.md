# FloodMapper workspace — Aasritha6

Kota Aasrita ([@Aasritha6](https://github.com/Aasritha6)), IIIT Sri City

## Dataset source

**STURM-Flood** (Notarangelo, Wirion & van Winsen), on Zenodo: <https://doi.org/10.5281/zenodo.12748983>, licensed CC BY 4.0. The same data is mirrored on Kaggle as *Satellite Imagery Dataset for Flood Mapping*. The dataset paper is in *Big Earth Data* (2025): <https://doi.org/10.1080/20964471.2025.2458714>.

The dataset is one 4 GB `Dataset.zip`. Nothing from it is committed here. The notebook reads the zip's file list over HTTP range requests and extracts only a reproducible random sample (seed 42, 30 Sentinel-1 and 30 Sentinel-2 tiles with their masks, about 45 MB) into a local `data/` folder.

## Approach

1. **Understand the data first (Issue #41).** Folder structure, metadata, GeoTIFF properties, mask values, and how image values differ between water and dry pixels.
2. **Prepare the inputs.** Turn masks into binary water labels (value > 0, as in the official STURM-Flood code), handle nodata, scale each band using statistics from the training split only, and split by flood event (`ems_code`), not by tile, so tiles from one flood never appear in both train and test.
3. **Simple baseline.** A threshold on Sentinel-1 band 1 and a water index on Sentinel-2, to get a number any model has to beat.
4. **Segmentation model.** A small U-Net per sensor, evaluated with IoU and F1 for the water class, not only pixel accuracy (most pixels are dry).

## How to run

```sh
pip install rasterio numpy pandas matplotlib remotezip jupyter
jupyter notebook floodmapper_exploration.ipynb
```

The first cell downloads the sample. If you already have `Dataset.zip` extracted, set `DATA` to the folder containing `Dataset/` and skip that cell.

## AI assistance

Claude (Anthropic) wrote the notebook code, ran it on the real STURM-Flood data, and drafted this README.
