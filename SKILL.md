---
name: solidworks-automation
description: "支持 Blender 精细建模、STL 网格、DXF 截面与 SW 参考件转换。在 SolidWorks 中建立、修改、检查和导出零件、装配体及工程图。具名物品缺外形依据时，支持搜图选款后建模或先画 DXF。对已有零件支持在副本上分割、导出独立实体并核对几何。"
metadata: { "openclaw": { "homepage": "https://github.com/lpldzdyl-png/SolidWorks-Vision-CAD", "os": ["win32"], "requires": { "anyBins": ["python", "py"] } } }
---

# SolidWorks Vision CAD

## 获取完整技能

这是供支持本地工具的 AI 阅读的公开入口。实际工作流依赖技能目录中的脚本和参考资料。只需了解功能时可直接阅读下方说明。下载和安装按用户授权范围执行。

- [Download the complete agent skill](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/solidworks-automation.zip)
- [Windows setup](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.2.0-Windows.zip)
- [Source and tests](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.2.0-source.zip)

### Portable package 1.2.0

```json
{
  "name": "solidworks-automation",
  "version": "1.2.0",
  "url": "https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/solidworks-automation.zip",
  "sha256": "c35870578c232673d4906139c24e8e3a78b1697d7e2ecf4ae720d0d767373a39",
  "entrypoint": "solidworks-automation/SKILL.md"
}
```

1. 校验 ZIP 的 SHA-256，核查内容后解压到新目录。保留整个 `solidworks-automation` 文件夹，勿覆盖已有定制技能。资源路径相对于解压后的技能根目录。
2. 读取其中的 `SKILL.md` 和 `README.md`。客户端支持本地技能时，按其规则导入整个目录。若要启动 CAD，先按包内说明准备 Windows 64 位 Python 3.10+、独立虚拟环境和本机可用的 SolidWorks。安装 Python 依赖需要网络。
3. 先根据实际任务决定是否需要联网、搜图、建模或分件。不具备文件执行能力时可以说明流程或生成计划，不能声称已生成原生 CAD 文件。

## 先确定依据和任务

- **物品名、俗称或型号缺少外形依据**。按联网识图建模（`subskills/solidworks-web-modeling/SKILL.md`）展示有来源且带编号的候选图。即使只有一款，也要等用户实际确认。未确认前只做检索和记录，暂停规划、画图和启动 CAD。拒绝后换词重搜，暂停时等待，取消时停止。换款使旧计划失效。确认过同一款后可以直接改参数。
- **指定图纸、纯几何、已有模型或要求离线**。遵循用户提供的依据。明确离线时禁止外部检索和自动下载，设置 `SW_API_LOOKUP_NETWORK=off`。不要上传私人图纸、路径、项目代号、照片和非公开尺寸。缺外形或比例依据时说明局限。外观近似可记录假设，制造或配合缺关键尺寸时先确认。
- **分件、拆壳或分块打印**。按智能分件（`subskills/solidworks-body-split/SKILL.md`）核对目标、结构证据与用途。新建时优先分开建，现有多实体优先直接另存。只对副本切割。先区分套口与平接面，无法判断且会改变结构时请用户选方案。保留源文件和全部未保存的工作。
- **Blender、精细外观和网格转换**。按包内 `subskills/blender-automation/SKILL.md`执行。微小机械孔和配合保留在 SolidWorks，浮雕和纹理用 Blender。允许将已知单位的 STL 转为 BLEND，提取指定 Z 高度的 DXF 截面，或按明确要求生成 SW 图形参考件。仅 Blender 作业无需启动 SW。网格不含可驱动的草图特征。
- **其他操作**。查子技能索引（`SUBSKILLS.md`）选择参数规划、螺纹孔、圆角倒角、工程图或 AutoCAD。已有零件修改、装配、运动、外观、网格、批处理、MCP 与未封装 API 按需查自动化执行手册（`references/automation-guide.md`）对应章节。只读取当前步骤需要的资料。

## 执行原生操作

安装器在本技能根目录创建独立 Python 环境。独立 ZIP 可按配置说明（`README.md#单独下载技能包`）准备依赖。`$SW` 为本文件所在目录的绝对路径。以任务目录为输出位置。后续 Python 命令统一使用 `$py`，不向系统 Python 自动安装依赖。

```powershell
$py = Join-Path $SW '.venv\Scripts\python.exe'
if (!(Test-Path -LiteralPath $py)) { throw '缺少技能运行环境，请运行安装或修复命令。' }
$env:SW_AUTO_INSTALL_DEPENDENCIES = 'off'
& $py -B -X utf8 "$SW\scripts\sw_preflight.py" --no-install
if ($LASTEXITCODE -ne 0) { throw '原生操作自检失败，请核对环境。' }
```

1. 根据 capabilities.yaml（`capabilities.yaml`） 和 `scripts/backend_router.py` 核对版本与能力。三项增强功能均为 `pilot`，需人工复核。缺少本机 SolidWorks 时仍可做选图、计划或允许的开放格式操作，明确未生成的原生文件。
2. 单次串行使用 `scripts/sw_session.py` 的 `SolidWorksSession`，仅管理本次拥有的文档。几何尺寸用毫米记录，在进入 SolidWorks API 时用 `sw_connect.mm` 转为米一次。草图与特征见零件建模（`references/part-modeling.md`），组件和配合见装配（`references/assembly.md`）。对未封装接口按查证流程（`references/api-lookup.md`）核查相应版本。
3. 执行前检查输入路径、配置、外部引用和输出冲突。只向新的目标写文件，除非用户明确要求原地更新。需要交付工程图时读取出图与复核（`subskills/solidworks-engineering-drawing/SKILL.md`）。

## 验收

核对返回值、重建、保存、重开与实体数据。用 `scripts/sw_review.py` 的 `run_review()` 获取等轴测、前、俯、右视图和审查报告，查看预览、问题和输出路径。参照复核要求（`references/review.md`）检查尺寸、比例、孔位、分件边界和外观。失败或证据不足时说明未完成项。交付实际文件、预览及必要的来源、估算和限制，区分原生可编辑特征、静态子件与参考网格。
