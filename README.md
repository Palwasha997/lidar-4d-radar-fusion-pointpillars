# lidar-4d-radar-fusion-pointpillars# Simple LiDAR + 4D Radar BEV Fusion (PointPillars-based)

A lightweight PyTorch reimplementation inspired by **PointPillars** (Lang et al., CVPR 2019) extended with a **4D Radar fusion branch** for 3D object detection.

## Architecture
- **LiDAR Branch:** Pillar Feature Net (`x, y, z, intensity`) → 2D BEV Pseudo-Image (64 channels)
- **4D Radar Branch:** Pillar Feature Net (`x, y, z, velocity, rcs`) → 2D BEV Pseudo-Image (32 channels)
- **BEV Fusion:** Channel concatenation + `1x1 Conv2d` (96 → 64 channels)
- **Backbone:** 2D CNN (`Conv2d + BatchNorm + ReLU`)
- **Detection Heads:** Classification (`num_classes=3`) and 3D Box Regression (`dx, dy, dz, l, w, h, yaw`)

## How to Run
Open the `.ipynb` notebook in **Google Colab** and run all cells sequentially. No heavy GPU or external dataset setup is required for the dummy-data verification run.
