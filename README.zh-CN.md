# EBSD2CPFE Studio

[English](README.md) · **简体中文**

从 EBSD 数据建立 Abaqus 晶体塑性有限元 RVE 模型。软件重构晶粒，将二维组织映射到规则的 C3D8 网格，导出适用于 [Oxford UMAT](https://github.com/TarletonGroup/CrystalPlasticity) 的 INP 文件。

**[下载 Windows x64 安装包 · v0.1.0](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/download/v0.1.0/EBSD2CPFE_Setup_Protected.exe)** · [版本说明](https://github.com/Lvvzz/EBSD2CPFE-Studio/releases/tag/v0.1.0) · [SHA-256 校验值](SHA256SUMS.txt)

运行 `EBSD2CPFE_Setup_Protected.exe`，选择空目录，点击“开始安装”。安装包自带运行环境。

## 划分网格后，织构变了多少？

下面这份钽样品的 EBSD 数据，清理后有 87 个晶粒。划分成 230 × 158 的面内网格后，模型里还剩 72 个。两组极图看起来很接近，{100} 峰值也只从 2.517 变到 2.524 MRD。但回到组织图上看，有 15 个晶粒消失，还有 1 个晶粒断开了。选网格尺寸时，这两项结果值得一起看。

![钽样品的原始 EBSD 极图与 RVE 极图](docs/screenshots/05.png)

在“极图对比”中勾选原始 EBSD 和 RVE 模型，选择同一物相。扫描点按面积加权，模型晶粒按体积加权。有符号差值取 RVE 减 EBSD。需要自己作图时，可以导出取向、极密度数据以及 Python、MATLAB 或 MTEX 脚本。

默认核函数为 **MTEX · DVP**，半宽角 10°。高精度模式默认按 0.5° 的内部步长计算，每隔 2° 输出一个值。差值页的“网格差异”表示换一个内部步长复算后，差值图变化了多少。与 MTEX 独立计算结果的误差需要另行比对。

## 从扫描数据到 INP

1. **导入和重构。** 在“数据导入”中打开 ANG、CTF 或配对的 CPR/CRC 文件。CPR 和 CRC 需要同名，放在同一目录。核对长度单位、物相和建模区域。进入“晶粒重构”后，先看看未索引区是不是实际孔洞，再决定是否填补。
2. **划分网格。** 在“规则网格”中设置 X、Y 方向的单元数、总厚度和层数。同时勾选“网格线”和“原始晶界”，可以看到哪些晶界被网格截断。厚度方向各层沿用同一幅二维组织，增加层数只能细化网格，无法补出未测量的三维晶粒形貌。
3. **赋予材料参数。** “材料设置”默认使用晶粒平均取向。前六个常数依次为三个 Bunge 欧拉角（度）、晶粒编号、材料编号和标志位 0。附加参数从 `PROPS(7)` 开始。请按所用 UMAT 核对参数顺序、单位和 `DEPVAR`。
4. **按需设置载荷。** 边界条件默认关闭。图中的双轴蠕变算例在“边界条件”和“分析步设置”中指定 X 向 +400 MPa、Y 向 −200 MPa，加载 100 s 后保持名义应力 10 h。蠕变响应由所用 UMAT 决定。
5. **检查和导出。** 在“模型检查”中定位消失或断开的晶粒。如果这些晶粒会影响分析结果，可以加密网格再比较。最后在“模型导出”中核对 INP 预览，保存模型和质量报告。正式求解前，建议先在 Abaqus 中执行数据检查。

<details open>
<summary>查看数据导入、晶粒重构和规则网格</summary>

![选择钽样品扫描数据和建模区域](docs/screenshots/01.png)
![对照清理前后的晶界](docs/screenshots/02.png)
![叠加显示单元网格和原始晶界](docs/screenshots/03.png)

</details>

<details open>
<summary>查看材料卡、周期性边界条件和双轴蠕变加载历程</summary>

![查看单个晶粒的材料参数](docs/screenshots/04.png)
![周期面和加载方向](docs/screenshots/06.png)
![加载和保载阶段](docs/screenshots/07.png)

</details>

<details open>
<summary>查看模型检查和 INP 导出</summary>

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
