# 四个试用案例

<a id="blender"></a>
## 微型斜纹环 · 从 Blender 到 STL、DXF 和 SW

> 做一个外径 8 mm、高 3 mm、孔径 2 mm 的斜纹环，24 道纹，纹深 0.18 mm。给我 Blender 源文件、打印网格和中间截面。

已安装技能后，在可写的项目目录打开 PowerShell。以下命令使用默认安装位置和已配置的 Blender。每次指定新输出目录。

```powershell
$homeDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skill = Join-Path $homeDir 'skills/solidworks-automation'
$py = Join-Path $skill '.venv/Scripts/python.exe'
$bridge = Join-Path $skill 'subskills/blender-automation/scripts/bridge.py'
& $py -B -X utf8 $bridge --fluted 8 3 2 0.18 24 --section-z 1.5 --out ring
```

检查 `ring/model.blend`、`model.stl`、`section.dxf` 和 `report.json`。STL 应有 26,880 个三角面，包围盒为 8 × 8 × 3 mm。DXF 的两个闭环分别对应内孔与外缘。该截面重新拉伸会得到直纹，无法还原沿高度旋转的纹路。

已有 SolidWorks 时，可从保存的 BLEND 继续，另存图形参考件。

```powershell
& $py -B -X utf8 $bridge --input ring/model.blend --sw-reference --out ring-sw
```

查看 `ring-sw/report.json` 的 `sw_graphics_reference` 与四视图。示例中尺度检查通过，审查器对缺少驱动草图发出警告。若要求参数化编辑，必须在 SW 中保留或重建特征。实际打印前另行检查壁厚、间隙及设备分辨率。

把 DXF 交给 AutoCAD 继续标注时请核实单位。下方安装板示例含圆和其他图元，不能直接当作本入口的直边多段线输入。

## 收纳盒 · 先选款，再看接缝

> 给我找两款收纳盒，图要能看清上盖与盒身的连接方式，先等我确认。

先检查是否有明确的图片编号和出处。用“都不对，重新找”测试新一轮是否重新编号。再回复“先别做”，此时不应启动 CAD。确认后，可以对已有零件使用分件检查模式（技能包内的 `subskills/solidworks-body-split/references/run.md`）。

平接盖检查能否用贯穿平面切开。套叠盖要确认内外壁、套入深度及间隙。仅有实心外观模型时，切一刀无法得到正确的盒口结构。独立子件如需可编辑特征树，请明确要求分别重建。

## 猫爪杯 · 资料不足时保留未知项

> 我想做双层猫爪杯。展示两张实拍参考图，区分杯内轮廓和外部装饰，暂时只做方案。

选定后让 AI 列出可见外形、已知尺寸、估算值和未知项。没有剖面依据时，不应声称已经复原内腔厚度或准确容量。若杯身与装饰是一体成型，也不应仅凭颜色分件。

## 安装板 · 离线回读

> 不联网。画一块 120 × 80 mm 的安装板，四角各切去 6 × 6 mm 的直角三角形。四个 Ø8 通孔中心各距相邻原始边 12 mm，板中心开 Ø38 孔。先交付毫米单位 DXF。

在源码包解压后的根目录使用已装好 ezdxf 的解释器运行 `python docs/demo_plate.py demo-output`。选择一个尚未存在的目录。脚本生成 [DXF](plate.dxf)，回读轮廓及孔，再输出 [SVG](plate.svg)。核对 8 个顶点、4 个安装孔和中心孔。要进一步生成原生零件，还需要板厚与本机 SolidWorks。
