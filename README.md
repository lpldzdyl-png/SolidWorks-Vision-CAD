# SolidWorks Vision CAD · 识图建模、智能分件与 Blender 联动

**增强版 1.2.0** · Windows x64 · Python 3.10+ · [English](README.en.md)

在 Codex 里说出要做的零件和交付格式。用 SolidWorks 保留孔位和配合尺寸，用 Blender 做细纹与浮雕，用 AutoCAD 处理二维图纸。仍支持看图选款和在零件副本上智能分件。

[下载 AI 技能包](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/solidworks-automation.zip) · [下载 Windows 安装包](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.2.0-Windows.zip) · [阅读 SKILL.md](SKILL.md) · [完整源码 ZIP](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.2.0-source.zip)

**选哪个文件？** AI 客户端使用 `solidworks-automation.zip`，内含 313 个技能文件。Windows 用户使用带 `Windows` 的一键安装包。开发者下载带 `source` 的完整源码包，包含测试、文档与可复现的打包脚本。

## 1.2.0 新增 Blender 建模与转换

> 用 Blender 做一个外径 8 mm、高 3 mm、中心孔直径 2 mm 的斜纹环，24 道纹，纹深 0.18 mm。保留 BLEND，导出毫米 STL 和 Z=1.5 mm 的 DXF 截面，再存成 SolidWorks 参考件并核对尺寸。

![斜纹环导入 SolidWorks 后的等轴测、正面、顶部和右侧视图](blender-ring.png)

这个例子用 Blender 5.1.0 和 SolidWorks 2024 SP5.0 运行过。STL 回读和 SW 包围盒均为 **8 × 8 × 3 mm**，截面包含两个闭合轮廓。[查看复现命令与检查项](examples.md#blender)

| 想做什么 | 输入和结果 |
| --- | --- |
| 在网格上继续雕刻 | STL、OBJ 需指定单位，GLB 按米读取。生成 BLEND 和毫米 STL |
| 交给切片软件 | 从 BLEND 导出 STL，回读尺寸、三角面和拓扑。打印前仍须检查壁厚和间隙 |
| 交给二维 CAD | 按世界 Z 高度取水平截面，输出 DXF 闭合折线。仅含轮廓，不含尺寸标注 |
| 将二维轮廓拉伸 | 仅接收 XY 平面闭合直边 LWPOLYLINE，给出高度后生成等截面体 |
| 在 SolidWorks 对照外形 | 生成图形参考 SLDPRT，附四视图和尺寸检查。需要可编辑孔、草图或配合时，保留原生母件或按尺寸重建 |

**Blender 需单独安装。** 支持 PATH 和 Windows 标准安装目录。便携版可把 `BLENDER_EXE` 设为 `blender.exe` 的完整路径，重启客户端后生效。只做 Blender 与 DXF 转换无需启动 SolidWorks 或 AutoCAD。原生 DWG 仍由 AutoCAD 工作流处理。

## 给 AI 使用

把下面这段话发给能访问网络、读取本地文件和运行 Python 的 AI。只想了解流程时，直接阅读[纯文本入口](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SKILL.md)即可。

```text
请下载 https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/solidworks-automation.zip
先检查压缩包内容，保留完整的 solidworks-automation 目录，阅读其中的 SKILL.md 和 README.md。
按当前客户端的技能目录规则安装，保留已有定制内容。检查运行条件后告诉我能做哪些操作。
先不要启动 CAD 或修改现有模型。
```

不同客户端的技能目录和执行权限各异。单独复制 `SKILL.md` 会缺少脚本和参考资料。纯聊天客户端可以参考说明，原生建模需要能访问本机 SolidWorks 的执行环境。

## 在 Windows 上安装

1. 准备 Codex 和 64 位 Python，推荐 Python 3.12。原生建模还需要本机安装可用的 SolidWorks 并至少启动过一次。
2. 完整解压 **Windows 安装包**，保留其中的 `skill.zip`。双击 `一键安装.cmd`。也可下载上方的完整源码 ZIP，解压后在源码根目录运行同名文件。
3. 安装器为当前用户创建 `.venv` 并联网下载 Python 依赖。看到“安装完成”后，重新打开 Codex，新建对话。

默认安装到 `%USERPROFILE%\.codex\skills\solidworks-automation`。设置了 `CODEX_HOME` 时使用该目录下的 `skills`。安装时不启动 CAD，不注册 MCP。已有同名技能请先保留自定义内容。更多操作见[安装与恢复](安装说明.txt)。

## 从带盖盒开始

> 用 $solidworks-automation 给我看两种带盖收纳盒的实物图，标上编号，等我选款再建模。

有联网和读图能力的客户端应先显示候选图或带图的来源页面。回复“都不对，换成透明盒身”可以重新搜索。确定款式后，按实际编号继续。

> 选 1B。长 160、宽 100、总高 60 毫米。盒身和盒盖分别建模，给我四视图，并列出估算尺寸。

已有文件时可以跳过搜图。

> 检查我附上的 SLDPRT。保留原件，已经分好的实体直接另存。若盒盖套住盒口，先说明哪些结构需要重建。

| 情况 | 处理方式 |
| --- | --- |
| 指定图纸、尺寸或离线任务 | 按给定资料作业。缺少比例尺时标明估算项 |
| 已有多实体 | 按部件名称另存，重开核对体积、质心与边界 |
| 单实体，平面可以完整切开 | 支持沿 X、Y、Z 轴法向的贯穿平面和连续分割，隐藏的相交实体也会受影响 |
| 套口、斜面、曲面接缝或局部切割 | 先核对结构，再单独重建或使用合适的原生操作 |

**三项增强能力均在试用阶段。** 分件脚本导出独立的静态实体，不继承原参数历史。`geometry_checked` 表示通过脚本的几何检查，仍需查看预览和核对配合。照片无法提供的内部结构、加工尺寸与公差需要另行确认。

## 可以复现的 DXF 示例

![从实际 DXF 回读的 120 × 80 mm 安装板，中心孔直径 38 mm，四孔直径 8 mm](plate.svg)

[下载安装板 DXF](plate.dxf) · 生成脚本位于源码包的 `docs/demo_plate.py`。

图中轮廓来自脚本写出后重新读取的 DXF。这个示例只需要 Python 和 ezdxf，不需要启动 SolidWorks。另见[选图、分件、猫爪杯和安装板示例](examples.md)。

## 维护与验证

在已安装 Python 启动器的电脑上，从安装包解压目录运行以下命令。

```powershell
py -3 -X utf8 install.py --check
py -3 -X utf8 install.py --verify
```

第一条校验安装源，第二条对比已安装的全部受管文件。`--repair` 补齐缺失文件并检查依赖。遇到用户修改会停止并列出冲突。`--uninstall` 将整个技能目录移入备份目录。详见[版本记录与测试步骤](validation.md)。

请勿在公开问题中上传客户图纸、模型、内部项目名或本机路径。只提供脱敏的复现步骤、版本与报错。

## 来源

基于 [SolidWorks Automation Skill 2.2.0](https://github.com/wzyn20051216/solidworks-automation-skill) 的增强版，保留原项目的 [MIT 许可和版权声明](LICENSE)。增强版版本号独立维护。仓库不含 SolidWorks、AutoCAD、Blender 或其许可证。
