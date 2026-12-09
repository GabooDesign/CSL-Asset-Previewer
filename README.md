
# CSL Asset Previewer

**A standalone 3D asset inspection and validation tool for Cities: Skylines modders.**

<p align="center">
  <img src="images/project-preview.png" alt="CSL Asset Previewer - Project Preview" width="100%">
</p>

<p align="center">
  A dedicated environment for creators to preview, inspect and validate their own Cities: Skylines vehicle assets without launching the game.
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#supported-formats">Supported Formats</a>
</p>

---

## Overview

**CSL Asset Previewer** is a standalone 3D visualization and inspection tool designed for creators and modders developing custom vehicle assets for *Cities: Skylines*.

The application allows users to inspect their own 3D models and textures during the development process, providing a convenient way to verify their work without having to launch the game's Asset Editor. It offers a dedicated environment for previewing 3D models, examining texture maps, switching between LOD models, and evaluating materials under different lighting conditions.

By reproducing key visual aspects of the game's asset workflow, CSL Asset Previewer helps creators identify potential issues and validate their assets before importing them into the game.

## Features

### 3D Model Viewer

- Preview FBX, GLB and GLTF models.
- Orbit camera and adjustable zoom.
- First-person inspection mode.
- Automatic model framing and positioning.
- Triangle counter with a 7,000-triangle reference threshold.

### Texture Inspection

Supports the following texture maps:

| Suffix | Map | Description |
|---|---|---|
| `_d` | Diffuse | Base vehicle texture |
| `_a` | Alpha | Transparency information |
| `_c` | Color | Color variation mask |
| `_i` | Illumination | Emissive and lighting information |
| `_s` | Specular | Surface reflectivity |
| `_n` | Normal | Surface detail and relief |

### Material Visualization

- Custom vehicle material shader.
- Night mode with enhanced emissive intensity.
- Color variation controls.
- Specular-based visual inspection.
- Normal map visualization on the model.

### Lighting and Environment

- Day and night HDR environments.
- Automatic environment switching.
- Directional lighting adjustments.
- Environment-based reflections for material inspection.

### LOD Management

- Automatic LOD0 and LOD1 detection.
- Quick switching between model levels.
- Model refresh while preserving camera and selection state.

### Interface

- Adjustable interface scaling.
- Persistent user preferences.
- Organized model and texture panels.

## Download

Get the latest version from the GitHub Releases section.

[**Download the latest release**](../../releases/latest)

The release package contains the application files required to run CSL Asset Previewer.

## Installation

1. Download the latest release ZIP file.
2. Extract its contents into a folder.
3. Run the application executable.
4. Select the folder containing your vehicle assets.
5. Select a model or texture to begin inspection.

No source project or development environment is required.

## Supported Formats

| Asset | Supported formats |
|---|---|
| 3D Models | FBX, GLB, GLTF |
| Textures | PNG, JPG, JPEG, WEBP, BMP, TGA |
| Environment | HDR images supplied as JPG |

## Screenshots

### Main Interface + 3D Model Preview + Texture Inspection

![Main Interface](images/Daylight.png)

### Night Environment + Change Lighting Map On/Off

![Night Environment with Lighting On](images/Nightlight-lightingOn.png)

![Night Environment with Lighting Off](images/Nightlight-lightingOff.png)

## Credits and References

### Technical Reference

This project uses [CSL Modding](https://cslmodding.info/) as a technical reference for understanding *Cities: Skylines* asset creation conventions, texture maps, material properties and LOD requirements.

- **CSL Modding:** https://cslmodding.info/
- **Repository:** https://github.com/comradeintense/cslmodding

CSL Modding is an independent community resource. It is credited as a technical reference and is not part of the CSL Asset Previewer development team.

### HDR Environment Maps

The following environment maps from [Poly Haven](https://polyhaven.com/) are used for environmental lighting and material visualization:

| Environment | HDRI |
|---|---|
| Day | [Kloofendal 48d Partly Cloudy Puresky](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) |
| Night | [Qwantani Moon Noon Puresky](https://polyhaven.com/a/qwantani_moon_noon_puresky) |

**Source:** Poly Haven — HDRI environment maps.

## Project Information

**Project:** CSL Asset Previewer  
**Category:** 3D Asset Visualization and Validation Tool  
**Engine:** Godot Engine  
**Target audience:** Cities: Skylines asset creators and modders  
**Purpose:** Independent inspection and validation of custom vehicle assets outside the game.

## Disclaimer

CSL Asset Previewer is an independent community tool and is not affiliated with, endorsed by, or associated with Colossal Order or Paradox Interactive.

*Cities: Skylines* is a trademark of its respective owners.

---

<p align="center">
  <sub>CSL Asset Previewer · Independent tool for Cities: Skylines asset creators</sub>
</p>
