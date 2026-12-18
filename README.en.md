# SolidWorks Vision CAD

[简体中文](README.md) · Version 1.1.1 · Windows x64 · Python 3.10+

Choose a reference image before modeling an object. For an existing SolidWorks part, inspect the body boundaries on a copy, export separate solids, and compare their geometry after reopening.

- [Portable skill ZIP](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/solidworks-automation.zip) for agents that can load local skills. Keep the entire `solidworks-automation` folder together. The [entry point](SKILL.md) and detailed instructions are primarily in Chinese.
- [Windows installer](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.1.1-Windows.zip) for Codex. Extract the outer archive and run `py -3 -X utf8 install.py` with 64-bit Python, preferably 3.12. Installation downloads dependencies into a dedicated virtual environment. Reopen Codex.
- [Skill checksum](solidworks-automation.zip.sha256), [full source](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.1.1-source.zip) and [DXF example](plate.dxf).

Try “Use $solidworks-automation to show me two lidded storage boxes. Wait for my choice before opening SolidWorks. Model the lid and body separately.”

Image selection requires search and image viewing. Native modeling requires a working local installation of SolidWorks. Both enhanced workflows are pilot features. The split script cuts every intersected solid with an axis-aligned plane and exports static bodies. Overlapping joints may require separate modeling. Check dimensions, views and fit before use.

Run `install.py --check` to check the package, `--verify` to compare installed files, `--repair` to restore missing files, or `--uninstall` to move the entire skill into a backup folder. Unknown local edits stop the upgrade.

Based on [SolidWorks Automation Skill 2.2.0](https://github.com/wzyn20051216/solidworks-automation-skill). The original [MIT license](LICENSE) is preserved.
