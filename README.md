# Data Annotation for Faster R-CNN (Global Wheat Detection)

This repo contains a small EDA + data-prep notebook that converts the Kaggle **Global Wheat Detection** training labels (`train.csv`) into simple text annotation files (`annotation.txt` and `test_annotation.txt`) commonly used by Faster R-CNN training pipelines.

The notebook:
- Loads `train.csv`
- Converts each `bbox` from `[x, y, w, h]` to corner format (`XMin, YMin, XMax, YMax`)
- (Optionally) visualizes a few images with drawn boxes
- Splits rows into **90% train / 10% test** (row-wise)
- Writes:
  - `annotation.txt` (train split)
  - `test_annotation.txt` (test split)

## Repository structure

Typical local layout (matches this workspace):

```
.
├─ eda-and-data-annotation-for-faster-rcnn.ipynb
├─ requirements.txt
├─ train.csv/
│  └─ train.csv
├─ train/                 # (optional) training images: <image_id>.jpg
├─ annotation.txt         # generated (or committed example)
└─ test_annotation.txt    # generated (or committed example)
```

Notes:
- The notebook can also run on Kaggle where the dataset root is `/kaggle/input/global-wheat-detection/`.
- If you don’t have images locally, the conversion step still works (it only needs the CSV). Plotting images requires the image files.

## Setup

1) Create/activate a virtual environment.

2) Install dependencies:

```bash
pip install -r requirements.txt
```

## Dataset location

The notebook tries these options in order:

1) **Kaggle** default path: `/kaggle/input/global-wheat-detection`
2) Environment variable `GWD_ROOT` pointing to the extracted dataset root on your machine
3) Current working directory (this repo)

### Option A — keep the dataset inside this repo

- Put the CSV at `./train.csv/train.csv` (already present in this workspace)
- Put images in `./train/` named like `<image_id>.jpg`

### Option B — point to an external dataset folder

Your dataset root should contain at least:

```
<GWD_ROOT>/train.csv
<GWD_ROOT>/train/
```

PowerShell example:

```powershell
$env:GWD_ROOT = "D:\datasets\global-wheat-detection"
```

## Run

Open and run the notebook:

- `eda-and-data-annotation-for-faster-rcnn.ipynb`

When it finishes, it writes `annotation.txt` and `test_annotation.txt` in the repo root.

## Output format

Each line in `annotation.txt` / `test_annotation.txt` is:

```
<image_path>,<xmin>,<ymin>,<xmax>,<ymax>,<class>
```

Example:

```
.../train/b6ab77fd7.jpg,834,222,890,258,usask_1
```

## Troubleshooting

- **“Image file not found …”**: you’re missing `./train/<image_id>.jpg` or your dataset root is wrong. Set `GWD_ROOT` or place images under `train/`.
- **TensorFlow install issues**: the notebook treats TensorFlow as optional for this workflow. If you don’t need it, you can remove `tensorflow` from `requirements.txt`.

