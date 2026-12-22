# Splat Provenance Viewer

An interactive WebGL2 3D Gaussian Splatting viewer that highlights which parts of a 3D splat were **observed** by input cameras vs. **generated** (extrapolated or occluded), inspired by World Labs' *Atlas: Autoregressive View Synthesis from Reconstruction to Generation* (`arXiv:2612.12474`).

![Splat provenance demo on a 32-camera World Labs Atlas scan](demo/splat-provenance.gif)

[Full 720p MP4 demo](demo/splat-provenance.mp4)

## How It Works

Standard `.ply` / `.spz` Gaussian splat files only store geometry and appearance (`xyz`, covariance, opacity, spherical harmonics), not per-splat provenance. Given a 3D Gaussian splat and a set of input camera poses, this viewer computes per-splat provenance geometrically:

1. **Frustum Check:** Projects each Gaussian center into each active observed camera.
2. **Z-Buffer Occlusion Check:** Rasterizes splat depths into a per-camera depth buffer so Gaussians hidden behind closer surfaces remain marked **Generated** even when they project inside a 2D camera frustum.
3. **Classification:**
   - **Emerald:** Multi-view observed (`2+` unoccluded input views)
   - **Cyan:** Single-view observed (`1` unoccluded input view)
   - **Rose:** Generated (`0` unoccluded input views)

## Features

- Pure browser WebGL2 EWA 3D Gaussian Splat renderer (zero build step)
- 4 visualization modes: **Provenance Tint**, **Pure Mask**, **Split Wipe** (RGB vs. Mask), and **Original RGB**
- **Dim Observed Splats** toggle to isolate generated geometry
- **+ Add Observed View Here** button to place new input cameras at any orbit viewpoint
- 3 built-in procedural splat demos (*Single-View Courtyard*, *Sparse 3-View Plaza*, *Partial Turntable Bust*)
- Drag-and-drop loader for binary little-endian 3DGS `.ply` files and NeRF/3DGS `transforms.json` camera poses *(convert `.spz` to `.ply` first)*

## Run Locally

Open `index.html` directly in a modern browser, or serve it with:

```bash
python3 -m http.server 8000
```
