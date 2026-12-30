# EBSD2CPFE Studio

**English** · [简体中文](README.zh-CN.md)

Build a crystal plasticity RVE for Abaqus from an EBSD scan. Studio reconstructs the grains, maps them onto a regular C3D8 mesh and writes an INP file for [Oxford UMAT](https://github.com/TarletonGroup/CrystalPlasticity).

**[Download for Windows x64 · v0.1.0](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.1.0/EBSD2CPFE_Setup_Protected.exe)** · [Release notes](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.1.0) · [SHA-256](SHA256SUMS.txt)

Run `EBSD2CPFE_Setup_Protected.exe`, choose an empty folder and click **开始安装**. The installer includes the runtime. The desktop interface is in Chinese.

## Build the model

1. **Import and reconstruct.** Open an ANG, CTF or CPR/CRC pair in **数据导入**. Keep paired files together with the same base name. Check the length unit, phase and region of interest. In **晶粒重构**, review unindexed areas before filling them. Some may be real pores.
2. **Choose the mesh.** Set the in-plane element counts, thickness and number of layers in **规则网格**. Turn on both grid lines and original grain boundaries to see where the mesh cuts across grains. Each layer repeats the same grain map. Adding layers refines the mesh through the thickness without adding new orientation measurements.
3. **Assign materials.** In **材料设置**, the default uses the mean orientation of each grain. The first six UMAT constants are the three Bunge Euler angles in degrees, grain ID, material ID and a zero flag. Additional constants start at `PROPS(7)`. Check the order, units and `DEPVAR` against your UMAT.
4. **Compare pole figures (optional).** In **极图对比**, select the original EBSD scan and the RVE. Choose a phase and the plane families to compare, then click **计算极图**. Open **差值极图** to see where pole density increased or decreased.
5. **Set the loading if needed.** Boundary conditions are off by default. In **边界条件** and **分析步设置**, the example ramps X to +400 MPa and Y to −200 MPa over 100 s, then holds nominal stress for 10 h. Your UMAT supplies the creep law.
6. **Check and export.** In **模型检查**, locate lost or disconnected grains. Try a finer mesh if these grains matter to your analysis. In **模型导出**, inspect the INP preview and save the model and quality report. Run an Abaqus data check before solving.

<details open>
<summary>Import, reconstruction and mesh</summary>

![Select the Ta scan and region of interest](docs/screenshots/01.png)
![Compare grain boundaries before and after cleanup](docs/screenshots/02.png)
![Check the element grid against the original boundaries](docs/screenshots/03.png)

</details>

<details open>
<summary>Material card, pole figures, periodic constraints and biaxial creep</summary>

![Inspect a grain’s UMAT constants](docs/screenshots/04.png)

**Pole figure comparison**

The top row shows the Ta scan weighted by the area each point represents. The bottom row shows the RVE weighted by grain volume. For {100}, the peak rises from 2.51739 to 2.52370 MRD after meshing, a change of about 0.25%.

![Pole figures for the original Ta scan and the meshed RVE](docs/screenshots/05.png)

The difference map subtracts the EBSD pole density from the RVE pole density at each direction. Positive values show an increase and negative values a decrease. This view reveals local changes even when the two peaks are close.

This example uses the default MTEX · DVP kernel with a 10° halfwidth. High precision uses a 0.5° internal spacing and outputs values every 2°. The grid comparison (网格差异) shows how sensitive the difference map is to the internal spacing. To repeat the calculation or redraw the figures, export the orientations, pole densities and Python, MATLAB or MTEX scripts from **数据导出**.

**Periodic constraints and biaxial creep**

![Periodic faces and loading directions](docs/screenshots/06.png)
![Loading ramp and hold](docs/screenshots/07.png)

</details>

<details open>
<summary>Model checks and INP export</summary>

The Ta scan contains 87 grains after cleanup. The 230 × 158 in-plane mesh retains 72 and loses 15. One of the retained grains splits into disconnected regions. These local changes are easy to miss if you compare peak pole densities alone.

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
