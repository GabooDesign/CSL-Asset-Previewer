# CSL Asset Previewer

**A 3D asset inspection tool for Cities: Skylines vehicles.**

<!-- PROJECT HERO IMAGE -->
<p align="center">
  <img src="images/project-preview.png" alt="CSL Asset Previewer - Project Preview" width="100%">
</p>

<p align="center">
  A standalone application for visualizing, inspecting and analyzing 3D vehicle assets from Cities: Skylines.
</p>

<p align="center">
  <a href="#download">Download</a> ·
  <a href="#features">Features</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#supported-formats">Supported Formats</a>
</p>

---

## Overview

**CSL Asset Previewer** is a standalone 3D visualization tool designed to inspect vehicle assets created for *Cities: Skylines*.

The application provides a dedicated environment for previewing 3D models, examining their texture maps, switching between LOD models and evaluating materials under different lighting conditions.

It is designed to simplify the asset inspection workflow without requiring users to open a full 3D modeling application.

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
- Specular-based partial transparency.
- Normal map visualization on the model.

### Lighting and Environment
- Day and night HDR environments.
- Automatic environment switching.
- Directional lighting adjustments.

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

**[Download the latest release](../../releases/latest)**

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

<!-- Add application screenshots below -->

### Main Interface
![Main Interface](images/screenshot-main.png)

### 3D Model Preview
![3D Model Preview](images/screenshot-3d.png)

### Texture Inspection
![Texture Inspection](images/screenshot-textures.png)

### Night Environment
![Night Environment](images/screenshot-night.png)

## Project Information

**Project:** CSL Asset Previewer  
**Category:** 3D Asset Visualization Tool  
**Engine:** Godot Engine  
**Purpose:** Cities: Skylines vehicle asset preview

## Disclaimer

CSL Asset Previewer is an independent community tool and is not affiliated with, endorsed by, or associated with Colossal Order or Paradox Interactive.

*Cities: Skylines* is a trademark of its respective owners.

---

<p align="center">
  <sub>CSL Asset Previewer · Independent tool for vehicle asset visualization</sub>
</p>
