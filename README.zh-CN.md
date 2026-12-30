# EBSD2CPFE Studio

[English](README.md) · **简体中文**

从 EBSD 数据建立 Abaqus 晶体塑性有限元 RVE 模型。软件重构晶粒，将二维组织映射到规则的 C3D8 网格，导出适用于 [Oxford UMAT](https://github.com/TarletonGroup/CrystalPlasticity) 的 INP 文件。

**[下载 Windows x64 安装包 · v0.1.0](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.1.0/EBSD2CPFE_Setup_Protected.exe)** · [版本说明](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.1.0) · [SHA-256 校验值](SHA256SUMS.txt)

运行 `EBSD2CPFE_Setup_Protected.exe`，选择空目录，点击“开始安装”。安装包自带运行环境。

## 从扫描数据到 INP

1. **导入和重构。** 在“数据导入”中打开 ANG、CTF 或配对的 CPR/CRC 文件。CPR 和 CRC 需要同名，放在同一目录。核对长度单位、物相和建模区域。进入“晶粒重构”后，先看看未索引区是不是实际孔洞，再决定是否填补。
2. **划分网格。** 在“规则网格”中设置 X、Y 方向的单元数、总厚度和层数。同时勾选“网格线”和“原始晶界”，可以看到哪些晶界被网格截断。厚度方向各层沿用同一幅二维组织，增加层数只能细化网格，无法补出未测量的三维晶粒形貌。
3. **赋予材料参数。** “材料设置”默认使用晶粒平均取向。前六个常数依次为三个 Bunge 欧拉角（度）、晶粒编号、材料编号和标志位 0。附加参数从 `PROPS(7)` 开始。请按所用 UMAT 核对参数顺序、单位和 `DEPVAR`。
4. **对比极图（可选）。** 在“极图对比”中勾选“原始 EBSD”和“RVE 模型”，选择同一物相和晶面族，点击“计算极图”。切换到“差值极图”，查看哪些方向的极密度升高或降低。
5. **按需设置载荷。** 边界条件默认关闭。图中的双轴蠕变算例在“边界条件”和“分析步设置”中指定 X 向 +400 MPa、Y 向 −200 MPa，加载 100 s 后保持名义应力 10 h。蠕变响应由所用 UMAT 决定。
6. **检查和导出。** 在“模型检查”中定位消失或断开的晶粒。如果这些晶粒会影响分析结果，可以加密网格再比较。最后在“模型导出”中核对 INP 预览，保存模型和质量报告。正式求解前，建议先在 Abaqus 中执行数据检查。

<details open>
<summary>查看数据导入、晶粒重构和规则网格</summary>

![选择钽样品扫描数据和建模区域](docs/screenshots/01.png)
![对照清理前后的晶界](docs/screenshots/02.png)
![叠加显示单元网格和原始晶界](docs/screenshots/03.png)

</details>

<details open>
<summary>查看材料卡、极图对比、周期性边界条件和双轴蠕变加载历程</summary>

![查看单个晶粒的材料参数](docs/screenshots/04.png)

**极图对比**

上排是钽样品的原始 EBSD 极图，按扫描点代表的面积加权。下排是 RVE 极图，按晶粒体积加权。以 {100} 为例，划分网格后，峰值从 2.51739 MRD 升至 2.52370 MRD，增幅约 0.25%。

![钽样品的原始 EBSD 极图与 RVE 极图](docs/screenshots/05.png)

差值图在每个方向上用 RVE 极密度减去原始 EBSD 极密度。正值表示该方向的极密度升高，负值表示降低。两组峰值接近时，仍可用差值图查看局部变化。

本例采用默认的 MTEX · DVP 核，半宽角为 10°。高精度模式下，内部计算步长为 0.5°，输出步长为 2°。“网格差异”反映改变内部计算步长后差值图的变化。需要独立复算或重新绘图时，可在“数据导出”中保存取向、极密度数据和 Python、MATLAB 或 MTEX 脚本。

**周期性边界条件与双轴蠕变**

![周期面和加载方向](docs/screenshots/06.png)
![加载和保载阶段](docs/screenshots/07.png)

</details>

<details open>
<summary>查看模型检查和 INP 导出</summary>

钽样品重构后有 87 个晶粒。映射到 230 × 158 的面内网格后，模型保留了 72 个晶粒，另有 15 个晶粒消失。保留下来的晶粒中，有 1 个被分成了互不连通的区域。即使极图峰值变化很小，也要检查这些位置。

![定位网格映射后出现异常的晶粒](docs/screenshots/08.png)
![核对 Abaqus 输入文件](docs/screenshots/09.png)

</details>

## v0.1.0 更新内容

- **极图对比。** 可以并排查看原始 EBSD、重构组织和 RVE 的极图，导出取向、极密度、差值图以及 Python、MATLAB 或 MTEX 绘图脚本。
- **精度检查。** 可选与 MTEX 兼容的 DVP 核或 vMF 核。软件会换一个内部步长复算，差值图变化较大或峰位发生明显偏移时会提示复核。
- **网格预览。** 修复了勾选“原始晶界”后网格线消失的问题。现在两层可以分别开关，也可以叠加查看。
- **桌面布局。** 标题栏和工具栏合并为一行，给模型预览留出更多空间。窗口较窄时，鼠标悬停在图标上即可查看命令名称和快捷键。

## 问题反馈

请联系 Lu Weizheng（[luwz@szlab.ac.cn](mailto:luwz@szlab.ac.cn)）。如果遇到报错，请附上数据格式、网格尺寸和出错步骤，方便复现。

by Lu Weizheng & Codex
