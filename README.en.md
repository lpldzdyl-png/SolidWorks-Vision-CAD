# SolidWorks Vision CAD

[简体中文](README.md) · Version 1.2.0 · Windows x64 · Python 3.10+

Choose a reference image before modeling an object. For an existing SolidWorks part, inspect the body boundaries on a copy, export separate solids, and compare their geometry after reopening.

- [Portable skill ZIP](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/solidworks-automation.zip) for agents that can load local skills. Keep the entire `solidworks-automation` folder together. The [entry point](SKILL.md) and detailed instructions are primarily in Chinese.
- [Windows installer](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.2.0-Windows.zip) for Codex. Extract the outer archive and run `py -3 -X utf8 install.py` with 64-bit Python, preferably 3.12. Installation downloads dependencies into a dedicated virtual environment. Reopen Codex.
- [Skill checksum](solidworks-automation.zip.sha256), [full source](https://raw.githubusercontent.com/lpldzdyl-png/SolidWorks-Vision-CAD/main/SolidWorks-Vision-CAD-1.2.0-source.zip) and [DXF example](plate.dxf).

## Blender exchange in 1.2.0

> Use Blender to make a ring with an 8 mm outside diameter, 3 mm height, 2 mm bore and 24 helical flutes 0.18 mm deep. Keep the BLEND, export a millimetre STL, cut a DXF section at Z = 1.5 mm and save a SolidWorks graphics reference.

![Four SolidWorks views of the imported fluted ring](blender-ring.png)

The STL and the SolidWorks reference both measured 8 × 8 × 3 mm in the Blender 5.1.0 and SolidWorks 2024 SP5.0 test. [Reproduce the example](examples.md#blender).

Install Blender separately. Use PATH, the standard Windows installation folder or set `BLENDER_EXE` to the executable and restart the client. The Blender and DXF steps run without SolidWorks or AutoCAD. Supply units for STL and OBJ. GLB uses metres. DXF extrusion accepts only closed, straight XY lightweight polylines. A horizontal section carries no drawing dimensions. A graphics SLDPRT carries no driving sketches. Keep the native CAD master for toleranced features and check wall thickness and clearances before printing.

## Reference images and splitting

Try “Use $solidworks-automation to show me two lidded storage boxes. Wait for my choice before opening SolidWorks. Model the lid and body separately.”

Image selection requires search and image viewing. Native modeling requires a working local installation of SolidWorks. All three enhanced workflows are pilot features. The split script cuts every intersected solid with an axis-aligned plane and exports static bodies. Overlapping joints may require separate modeling. Check dimensions, views and fit before use.

Run `install.py --check` to check the package, `--verify` to compare installed files, `--repair` to restore missing files, or `--uninstall` to move the entire skill into a backup folder. Unknown local edits stop the upgrade.

Based on [SolidWorks Automation Skill 2.2.0](https://github.com/wzyn20051216/solidworks-automation-skill). The original [MIT license](LICENSE) is preserved.
