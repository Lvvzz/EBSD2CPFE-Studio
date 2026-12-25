# EBSD2CPFE Studio

**English** · [简体中文](README.zh-CN.md)

**Build Abaqus crystal plasticity finite element models RVE from EBSD data**

by Lu Weizheng & Codex

**[Download for Windows x64 · v0.0.2](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.0.2/EBSD2CPFE_Setup_Protected.exe)** · [Release notes](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.0.2) · [SHA-256](SHA256SUMS.txt)

EBSD2CPFE Studio reconstructs grains from a 2D EBSD scan, maps them onto a regular grid and extrudes the grid into a quasi-3D representative volume element (RVE). It writes an Abaqus INP file with C3D8 elements for use with [OXFORD-UMAT](https://github.com/TarletonGroup/CrystalPlasticity).

## Installation

1. Download and run **EBSD2CPFE_Setup_Protected.exe**. The installer includes the runtime.
2. Select an empty folder and click **开始安装** (Start installation). For upgrades, use a new folder to keep the previous version and existing projects.
3. Launch the application and select **数据导入** (Import EBSD data). The desktop interface is in Chinese.

## From scan to INP

### 01 Import EBSD data · 数据导入

Open an ANG or CTF file, or a CPR/CRC pair. Paired files must share a base name and folder. Check the orientation map, axes, length unit and phases. Draw a rectangular region to model part of the scan.

![Import EBSD data](docs/screenshots/01.png)

### 02 Reconstruct grains · 晶粒重构

Set the misorientation threshold and merge small grains into neighbors of the same phase by point count or area. New projects fill small internal holes and extend neighboring regions into remaining unindexed points by default. Check for real pores before using these options. Drag the divider to compare the maps.

![Reconstruct grains](docs/screenshots/02.png)

### 03 Build a regular mesh · 规则网格

Choose the in-plane resolution, number of layers, total thickness and mapping method. The example uses **230 × 158 × 3** elements over a thickness of **3 μm**. Inspect the extruded mesh in 3D.

![Build a regular mesh](docs/screenshots/03.png)

### 04 Assign materials · 材料设置

Grain-average orientation is the default. Choose how to assign material IDs and set DEPVAR for your UMAT. Select a grain to inspect its material card. You can append constants manually or import a numeric TXT, CSV or DAT file.

![Assign materials](docs/screenshots/04.png)

### 05 Set boundary conditions · 边界条件

Choose periodic constraints, end-face constraints or symmetry on negative faces. Rotate the model, select a face and inspect its periodic counterpart. Thickness magnification only changes the display. Positive targets indicate tension and negative targets indicate compression.

![Set boundary conditions](docs/screenshots/05.png)

### 06 Define analysis steps · 分析步设置

Choose a linear ramp, creep or stress relaxation. Specify the ramp duration or the rate on the first loading axis. For creep, hold nominal stress after the ramp. The example ramps to +400 MPa along X and −200 MPa along Y over 100 s, then holds for 10 h.

![Define analysis steps](docs/screenshots/06.png)

### 07 Check the model · 模型检查

Review grain connectivity, phase fractions, element connectivity, materials, constraints and time increments. In this example, 15 grains disappear during mapping and one becomes disconnected. Locate affected grains before deciding whether to refine the mesh. Errors block export. Warnings require confirmation.

![Check the model](docs/screenshots/07.png)

### 08 Export the INP file · 模型导出

Choose an output folder and model name. Inspect the INP preview, then export the model with optional grain statistics, project settings, a quality report and a comparison image. Use batch export to compare mesh resolutions.

![Export the INP file](docs/screenshots/08.png)

## Before running Abaqus

- **Thickness.** Each layer repeats the measured 2D grain map. More layers refine the mesh through the thickness but cannot recover unmeasured 3D grain shapes.
- **UMAT interface.** The first six constants are three Euler angles, grain ID, material ID and a flag set to 0. Optional constants start at PROPS(7). Verify the definitions, orientation convention and units against your UMAT.
- **Solver checks.** Boundary conditions are off by default. If you leave them off, add loads and constraints in Abaqus. Run an Abaqus data check and validate the model with your UMAT before interpreting results.

## Feedback

Contact Lu Weizheng at [luwz@szlab.ac.cn](mailto:luwz@szlab.ac.cn).
