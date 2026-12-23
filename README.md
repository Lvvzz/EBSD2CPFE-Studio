# EBSD2CPFE Studio

**从 EBSD 扫描数据生成 Abaqus 晶体塑性有限元模型**

by Codex & Lu Weizheng

**[直接下载 Windows x64 安装包（v0.0.1，约 69 MB）](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.0.1/EBSD2CPFE_Setup_Protected.exe)** · [版本说明](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.0.1) · [SHA-256 校验值](SHA256SUMS.txt)

EBSD2CPFE Studio 从二维 EBSD 扫描数据中重构晶粒，将晶粒映射到规则网格，再沿厚度方向拉伸，生成由 C3D8 单元组成的准三维代表性体积单元（RVE），并导出 Abaqus INP 文件。

导出的 INP 文件面向 [OXFORD-UMAT 晶体塑性子程序](https://github.com/TarletonGroup/CrystalPlasticity)。
## 安装与启动

1. 点击上方下载链接，运行 **EBSD2CPFE_Setup_Protected.exe**。安装包自带运行环境。
2. 选择空目录，点击“开始安装”。升级时建议另选新目录，保留旧版和已有工程。
3. 启动 EBSD2CPFE Studio，进入“数据导入”页面。

## 从扫描到 INP

[数据导入](#01-数据导入) · [晶粒重构](#02-晶粒重构) · [规则网格](#03-规则网格) · [材料设置](#04-材料设置) · [模型检查](#05-模型检查) · [模型导出](#06-模型导出)

### 01 数据导入

打开 ANG、CTF 或配对的 CPR/CRC 文件。CPR 与 CRC 需要同名并放在同一目录。读取后，结合取向图和扫描信息核对坐标方向、长度单位及物相。需要局部建模时，可直接在图中框选矩形区域。

![数据导入页面，显示 Ta 样品的 IPF-Z 取向图及扫描统计](docs/screenshots/01.png)

### 02 晶粒重构

根据扫描质量设置孔洞填补方式和晶粒分割角度。小晶粒可按扫描点数或物理面积筛选，再合并到同相邻近晶粒。拖动图中的分隔线，对比清理前后的晶界。

![晶粒重构页面，对比清理前后的晶粒形貌和粒径分布](docs/screenshots/02.png)

### 03 规则网格

设置 X、Y 方向的单元数、厚度层数和总厚度，选择晶粒映射方法。示例采用 **230 × 158 × 3** 个单元，总厚度为 **3 μm**。生成后可切换到三维视图检查模型。

![规则网格页面，显示三维模型、网格尺寸及晶粒映射统计](docs/screenshots/03.png)

### 04 材料设置

选择晶粒取向和材料编号的赋值方式，按所用 UMAT 设置 DEPVAR。点击图中的晶粒，可查看该晶粒的取向、物相、单元数量及对应的材料卡。

![材料设置页面，高亮选中的晶粒并显示六个用户材料常数](docs/screenshots/04.png)

### 05 模型检查

检查晶粒连通性、相比例变化、网格和材料分配。**绿色 ✓ 表示该项已检查，仍需查看右侧结果。** 本例中，映射后有 15 个晶粒消失、1 个晶粒断开。点击下方列表中的“定位”可查看对应区域，再判断是否需要调整网格分辨率或映射方法。

![模型检查页面，定位映射后断开的晶粒并列出异常项目](docs/screenshots/05.png)

### 06 模型导出

选择输出目录，填写模型名，核对 INP 预览中的节点、单元和材料卡。可同时导出晶粒统计表、工程参数、质量报告和组织对比图。需要比较不同网格分辨率时，可使用批量方案。

![模型导出页面，显示 INP 预览、网格统计及输出文件清单](docs/screenshots/06.png)

## 在 Abaqus 中使用模型

- **厚度方向**　各层沿用同一幅二维晶粒组织。增加层数可以细化厚度方向的网格，无法恢复未测量的三维晶粒形貌。
- **材料接口**　导出的 INP 文件面向 [OXFORD-UMAT 晶体塑性子程序](https://github.com/TarletonGroup/CrystalPlasticity)。每个晶粒的用户材料卡依次写入三个欧拉角、晶粒编号、材料编号和标志位 0。使用前请核对所用 UMAT 版本对这六个常数的定义、取向约定和单位。
- **求解准备**　导出的模型尚未设置载荷和边界条件。请按研究目的补充设置，并在 Abaqus 中验证模型与 UMAT 的兼容性。

## 问题反馈

如有建议或遇到问题，请联系 Lu Weizheng（[luwz@szlab.ac.cn](mailto:luwz@szlab.ac.cn)）。
