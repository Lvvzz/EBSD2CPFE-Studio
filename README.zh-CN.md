# EBSD2CPFE Studio

[English](README.md) · **简体中文**

**傻瓜式一键生成软件！从 EBSD 数据生成 Abaqus 晶体塑性有限元RVE模型**

by Lu Weizheng & Codex

**[下载 Windows x64 安装包 · v0.0.2](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.0.2/EBSD2CPFE_Setup_Protected.exe)** · [版本说明](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.0.2) · [SHA-256](SHA256SUMS.txt)

EBSD2CPFE Studio 从二维 EBSD 扫描数据中重构晶粒，将晶粒映射到规则网格，再沿厚度方向拉伸，生成由 C3D8 单元组成的准三维代表性体积单元（RVE）。导出的 Abaqus INP 文件面向 [OXFORD-UMAT 晶体塑性子程序](https://github.com/TarletonGroup/CrystalPlasticity)。

## 安装与启动

1. 点击上方下载链接，运行 **EBSD2CPFE_Setup_Protected.exe**。安装包自带运行环境。
2. 选择空目录，点击“开始安装”。升级时建议另选新目录，保留旧版和已有工程。
3. 启动 EBSD2CPFE Studio，进入“数据导入”页面。桌面界面为中文。

## 从扫描到 INP

### 01 数据导入

打开 ANG、CTF 或配对的 CPR/CRC 文件。CPR 与 CRC 需要同名并放在同一目录。读取后，结合取向图和扫描信息核对坐标方向、长度单位及物相。需要局部建模时，可直接在图中框选矩形区域。

![数据导入](docs/screenshots/01.png)

### 02 晶粒重构

设置晶粒分割角度，按扫描点数或面积筛选小晶粒，再合并到同相邻近晶粒。新工程默认填补同相内部小孔并扩展其余未索引区，使用前请先排除真实孔洞。拖动分隔线可对比清理前后的晶界。

![晶粒重构](docs/screenshots/02.png)

### 03 规则网格

设置 X、Y 方向的单元数、厚度层数和总厚度，选择晶粒映射方法。示例采用 **230 × 158 × 3** 个单元，总厚度为 **3 μm**。生成后可切换到三维视图检查模型。

![规则网格](docs/screenshots/03.png)

### 04 材料设置

默认使用晶粒平均取向。选择材料编号的赋值方式，按所用 UMAT 设置 DEPVAR。点击晶粒可查看材料卡。附加常数可以手动输入，也可以从 TXT、CSV 或 DAT 纯数值文件导入。

![材料设置](docs/screenshots/04.png)

### 05 边界条件

可选择周期性约束、常规端面约束或负向面对称约束。旋转三维模型，点击边界面查看对应周期面。厚度放大只影响显示。目标值为正表示拉伸，为负表示压缩。

![边界条件](docs/screenshots/05.png)

### 06 分析步设置

可选择线性加载、蠕变或应力松弛。指定加载时间或首轴速率。蠕变方案在加载后保持名义应力。示例在 100 s 内将 X 向应力加载至 +400 MPa、Y 向加载至 −200 MPa，随后保载 10 h。

![分析步设置](docs/screenshots/06.png)

### 07 模型检查

核对晶粒连通性、相比例、单元连接、材料分配、约束及时间增量。示例中，映射后有 15 个晶粒消失、1 个晶粒断开。定位异常晶粒后，再判断是否需要加密网格。错误会阻止导出，需复核项须确认后方可导出。

![模型检查](docs/screenshots/07.png)

### 08 模型导出

选择输出目录，填写模型名，核对 INP 预览中的节点、单元和材料卡。可同时导出晶粒统计表、工程参数、质量报告和组织对比图。需要比较不同网格分辨率时，可使用批量方案。

![模型导出](docs/screenshots/08.png)

## 在 Abaqus 中使用模型

- **厚度方向**　各层沿用同一幅二维晶粒组织。增加层数可以细化厚度方向的网格，无法恢复未测量的三维晶粒形貌。
- **材料接口**　每个晶粒的用户材料卡依次写入三个欧拉角、晶粒编号、材料编号和标志位 0。附加常数从 PROPS(7) 开始。使用前请核对所用 UMAT 对参数的定义、取向约定和单位。
- **求解准备**　边界条件默认关闭。若未启用，请在 Abaqus 中补充载荷和约束。分析结果前，请先执行 Abaqus 数据检查，并验证模型与 UMAT 的兼容性。

## 问题反馈

如有建议或遇到问题，请联系 Lu Weizheng（[luwz@szlab.ac.cn](mailto:luwz@szlab.ac.cn)）。
