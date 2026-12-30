# EBSD2CPFE Studio

**English** · [简体中文](README.zh-CN.md)

Build a crystal plasticity RVE for Abaqus from an EBSD scan. Studio reconstructs the grains, maps them onto a regular C3D8 mesh and writes an INP file for [Oxford UMAT](https://github.com/TarletonGroup/CrystalPlasticity).

**[Download for Windows x64 · v0.1.0](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.1.0/EBSD2CPFE_Setup_Protected.exe)** · [Release notes](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.1.0) · [SHA-256](SHA256SUMS.txt)

Run `EBSD2CPFE_Setup_Protected.exe`, choose an empty folder and click **开始安装**. The installer includes the runtime. The desktop interface is in Chinese.

## How much does meshing change the texture?

In the tantalum scan below, 87 grains remain after cleanup. Mapping the scan onto a 230 × 158 mesh leaves 72. The pole figures still look very similar. The {100} peak changes from 2.517 to 2.524 MRD, yet 15 grains disappear and one splits into disconnected regions. Check both the texture and the grain map before settling on a mesh size.

![Pole figures for the original Ta scan and the meshed RVE](docs/screenshots/05.png)

In **极图对比**, select the same phase in the scan and the RVE. The signed difference is RVE minus EBSD. Studio weights scan points by area and model grains by volume. You can export the orientations, pole densities and plotting scripts for Python, MATLAB or MTEX.

The default **MTEX · DVP** kernel uses a 10° halfwidth. High precision uses a 0.5° internal grid and reports values every 2° by default. The grid comparison shows how much the difference map changes when Studio repeats the calculation at another resolution. It does not measure agreement with an independent MTEX run.

## Build the model

1. **Import and reconstruct.** Open an ANG, CTF or CPR/CRC pair in **数据导入**. Keep paired files together with the same base name. Check the length unit, phase and region of interest. In **晶粒重构**, review unindexed areas before filling them. Some may be real pores.
2. **Choose the mesh.** Set the in-plane element counts, thickness and number of layers in **规则网格**. Turn on both grid lines and original grain boundaries to see where the mesh cuts across grains. Each layer repeats the same grain map. Adding layers refines the mesh through the thickness without adding new orientation measurements.
3. **Assign materials.** In **材料设置**, the default uses the mean orientation of each grain. The first six UMAT constants are the three Bunge Euler angles in degrees, grain ID, material ID and a zero flag. Additional constants start at `PROPS(7)`. Check the order, units and `DEPVAR` against your UMAT.
4. **Set the loading if needed.** Boundary conditions are off by default. In **边界条件** and **分析步设置**, the example ramps X to +400 MPa and Y to −200 MPa over 100 s, then holds nominal stress for 10 h. Your UMAT supplies the creep law.
5. **Check and export.** In **模型检查**, locate lost or disconnected grains. Try a finer mesh if these grains matter to your analysis. In **模型导出**, inspect the INP preview and save the model and quality report. Run an Abaqus data check before solving.

<details open>
<summary>Import, reconstruction and mesh</summary>

![Select the Ta scan and region of interest](docs/screenshots/01.png)
![Compare grain boundaries before and after cleanup](docs/screenshots/02.png)
![Check the element grid against the original boundaries](docs/screenshots/03.png)

</details>

<details open>
<summary>Material card, periodic constraints and biaxial creep</summary>

![Inspect a grain’s UMAT constants](docs/screenshots/04.png)
![Periodic faces and loading directions](docs/screenshots/06.png)
![Loading ramp and hold](docs/screenshots/07.png)

</details>

<details open>
<summary>Model checks and INP export</summary>

![Locate grains affected by mapping](docs/screenshots/08.png)
![Inspect the Abaqus input deck](docs/screenshots/09.png)

</details>

## What's new in v0.1.0

- **Pole figures.** Compare the original scan, reconstructed grains and RVE side by side. Export orientations, pole densities, difference maps and plotting scripts for Python, MATLAB or MTEX.
- **Precision checks.** Choose the MTEX-compatible DVP kernel or vMF. Studio flags changes in the difference map or its peak direction when it repeats the calculation at a second grid spacing.
- **Mesh preview.** Turning on the original grain boundaries no longer hides the element grid. You can now switch the two layers on and off independently.
- **Desktop layout.** A single toolbar leaves more room for the model. In narrow windows, hover over an icon to see the command and its shortcut.

## Feedback

For a reproducible issue, please include the file format, mesh size and the step where it occurred. Contact [Lu Weizheng](mailto:luwz@szlab.ac.cn).

by Lu Weizheng & Codex
