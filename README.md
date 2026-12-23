# EBSD2CPFE Studio

**从 EBSD 扫描数据生成 Abaqus 晶体塑性有限元模型**

by Codex & Lu Weizheng

EBSD2CPFE Studio 将EBSD扫描的数据经过重构，映射到规则的网格，生成由 C3D8 单元组成的准三维代表性体积单元（RVE）模型。

## 下载与安装

在本仓库的 **Releases** 页面下载 Windows x64 安装包，校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。

1. 下载 Releases 中的 **EBSD2CPFE_Setup_Protected.exe**。
2. 运行安装程序，选择一个空目录，点击“开始安装”。安装包自带运行环境。
3. 启动 EBSD2CPFE Studio，从“数据导入”开始。升级时请选用新目录，保留旧版和已有工程。

## 从扫描到 INP

|  步骤  |  操作  |
| ---- | ---- |
| 数据导入 | 打开 ANG、CTF 或配对的 CPR/CRC 文件。CPR 与 CRC 需要同名并放在同一目录。核对长度单位、物相和建模区域。 |
| 晶粒重构 | 根据扫描质量设置孔洞填补、分割角度和小晶粒合并阈值。可按扫描点数或面积筛选。 |
| 规则网格 | 设置 X、Y 方向单元数、厚度层数和总厚度，选择晶粒映射方法并查看三维预览。 |
| 材料设置 | 选择晶粒取向和材料编号的赋值方式，按所用 UMAT 设置 DEPVAR。 |
| 模型检查 | 核对晶粒丢失、连通性、相比例变化以及网格和材料分配。✓ 表示已检查，请同时查看右侧异常列表。 |
| 模型导出 | 选择输出目录，核对 INP 预览，按需导出统计表和质量报告。支持批量设置多组网格方案。 |

## 使用模型前
- 本软件输出Abaqus 的.inp 模型是针对OXFORD-UMAT晶体塑性子程序的，仓库地址：https://github.com/TarletonGroup/CrystalPlasticity
- 每个晶粒的用户材料卡按顺序写入三个欧拉角、晶粒编号、材料编号和标志位 0。使用前请核对UMAT六个材料参数的定义、取向约定和单位。
- 导出的模型尚未设置载荷和边界条件。请在 Abaqus 中验证模型与 UMAT 的兼容性。

## 问题反馈

有什么建议或者问题反馈请联系Lu Weizheng ：luwz@szlab.ac.cn
