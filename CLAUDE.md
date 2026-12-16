# CLAUDE.md

## What this is

Radar clutter data set (Kopp, Kellner, Piroli, Dietmayer, "Tackling Clutter in Radar Data - Label Generation and
Detection Using PointNet++", ICRA 2023). The repository contains only the **automatic label generation** of the
paper (Sec. III): it rewrites the labels of the public RadarScenes data set into three classes, *moving object* (1),
*stationary* (2) and *clutter* (0). The PointNet++ clutter detector of the paper (Sec. IV-V) is not released (no code,
no weights).

## Layout

- `src/generate_clutter_labels.py` - the script. Iterates over `data/sequences.json`, opens each
  `data/<sequence>/radar_data.h5` in `r+` mode and, scene by scene (one sensor scan), relabels:
  original object class -> moving object, plus moving background detections within 0.3 m range and
  2°-4° azimuth (linear in |azimuth| up to 60°) of an object detection; remaining background detections with
  |vr_compensated| >= 0.5 m/s (or |vr| when the compensated velocity is NaN) -> clutter, else stationary.
  Overwrites the original labels in place; `--yes` skips the confirmation prompt.
- `src/clutter_labels.py` - `ClutterLabel` enum. Upstream has a typo (`@unqiue`) that makes it fail on import;
  the Docker image patches its own copy.
- `Example_Image.png` - example of labelled scans.

## Run (upstream)

```bash
pip install radar_scenes            # utility package of the data set (h5py, numpy; viewer pulls PySide6)
python3 src/generate_clutter_labels.py --dataset-path <RadarScenes root containing data/> [--yes]
```

## Docker (replication)

- `Dockerfile` (`python:3.10-slim`): `numpy<2`, `h5py`, `radar_scenes==1.0.4 --no-deps` (the Qt viewer
  dependencies are not needed), copies the repo to `/clutter-ds`, fixes the `@unqiue` typo in the image copy,
  runs as user `demo` (uid 1000). Default CMD `python3 docker/run_demo.py`. CPU only.
- `docker/fetch_sequences.py <out_dir> [sequence ...]` / `--list` - reads the 11 GB `RadarScenes.zip` on Zenodo
  (record 4559821, CC BY-NC-SA 4.0, no registration) through HTTP range requests and extracts only
  `data/sequences.json` and the chosen sequences' `scenes.json` + `radar_data.h5` (camera images are skipped).
- `docker/run_demo.py` - fetches `CLUTTER_SEQUENCES` (default `sequence_81 sequence_90 sequence_96`, the
  smallest ones) into `CLUTTER_DATA` (default: a temp dir), trims `sequences.json` to them, backs up the original
  h5 files, runs the upstream script with `--yes`, checks the output (labels only 0/1/2, all original object
  detections -> moving, no clutter below 0.5 m/s, other fields untouched) and prints the class distribution next
  to Table I of the paper (3.35 % / 5.57 % / 91.08 %), then `[demo] RESULT: PASS|FAIL`.
