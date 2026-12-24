# Michelson Interferometer Mount Design

**Master's research project · Precision Measurement / Metrology Lab (PMLab) · National Taiwan University (NTU) (2026)**

This project redesigns the beam path and the mounts of a two-axis Michelson laser interferometer that measures the x and y motion of a wafer stage. The new layout needs two fewer optical components: one beam bender and one right-angle prism. I designed the layout and 13 mounting parts in Autodesk Fusion.

> **Status:** design stage. The computer-aided design (CAD) models are finished. The parts have not been manufactured or installed, so this repository reports no measured performance.

<p align="center">
  <img src="docs/images/beam_path_before_after.svg" alt="Beam path before the redesign with 7 components and after the redesign with 5 components" width="820"><br>
  <em>Beam path before and after the redesign (top view, not to scale). Photodetectors are not drawn.</em>
</p>

## What changed

In the existing layout, the beam splitter sends one beam to the x-axis interferometer. The other beam needs a beam bender (5) and a right-angle prism (6) to reach the y-axis interferometer.

In the new layout, the laser head and the beam splitter are in line with the y-axis interferometer. The beam that passes through the splitter therefore reaches it directly, and the reflected beam goes to the x-axis interferometer. As a result, components 5 and 6 are no longer needed.

| | Before | After |
|---|---|---|
| Laser head | 1 | 1 |
| Beam bender | 2 | 1 |
| Beam splitter | 1 | 1 |
| Right-angle prism | 1 | 0 |
| Interferometer | 2 | 2 |
| **Total** | **7** | **5** |

Fewer optics also mean fewer mounts to make and fewer optics to align.

## New system

<p align="center">
  <img src="docs/images/assembly_overview.png" alt="CAD view of the wafer stage with both interferometers and the beam splitter mount on the frame" width="820"><br>
  <em>Both interferometers hang from the frame on pitch/yaw stages, facing the wafer stage.</em>
</p>

<p align="center">
  <img src="docs/images/assembly_laser_side.png" alt="CAD view of the laser side with laser head, holder plate, beam bender mount and beam splitter mount" width="700"><br>
  <em>The laser head stands vertically on its holder plate. The beam bender above it turns the beam into the horizontal plane.</em>
</p>

<details>
<summary>Photo of the existing system, before the redesign</summary>
<p align="center">
  <img src="docs/images/existing_system.jpg" alt="Existing wafer stage and interferometer setup in the laboratory" width="640"><br>
  <em>Existing setup in the laboratory. Equipment labels are blurred.</em>
</p>
</details>

## Mount design

- **More adjustment:** the existing interferometer mounts adjust only the pitch angle. The new ones use pitch/yaw stages, so both angles can be adjusted.
- **Adjustable optics:** the beam bender and the beam splitter sit on rotation stages, and each interferometer sits on a pitch/yaw stage, so each optic can be aligned after assembly.
- **Two-plate brackets:** each bracket has a frame plate, which bolts to the frame, and a stage plate, which carries the adjustment stage.
- **Several bolt positions:** each frame plate has a row of seven counterbored holes.

## Parts

Click a part name to open it in the GitHub 3D viewer. All dimensions are in millimetres (mm).

| No. | Preview | Part | Size (mm) | Name in Fusion (version) |
|---|---|---|---|---|
| 1 | <img src="docs/images/parts/01_Beam_Bender_Rotation_Stage_Holder_X_1.png" alt="Beam bender bracket, frame plate" width="150"> | [Beam bender bracket, frame plate](stl/01_Beam_Bender_Rotation_Stage_Holder_X_1.stl) | 280 × 216 × 10 | Beam bender Rotation state Holder (X axis) (1) (v22) |
| 2 | <img src="docs/images/parts/02_Beam_Bender_Rotation_Stage_Holder_X_2.png" alt="Beam bender bracket, stage plate" width="150"> | [Beam bender bracket, stage plate](stl/02_Beam_Bender_Rotation_Stage_Holder_X_2.stl) | 150 × 80 × 10 | Beam bender Rotation state Holder (X axis) (2) (v26) |
| 3 | <img src="docs/images/parts/03_Beam_Bender_Rotation_Stage_Plate.png" alt="Beam bender rotation stage plate" width="150"> | [Beam bender rotation stage plate](stl/03_Beam_Bender_Rotation_Stage_Plate.stl) | 30 × 30 × 6 | Beam bender Rotation state Plate (v7) |
| 4 | <img src="docs/images/parts/04_Beam_Splitter_Rotation_Stage_Holder_X_1.png" alt="Beam splitter bracket, frame plate" width="150"> | [Beam splitter bracket, frame plate](stl/04_Beam_Splitter_Rotation_Stage_Holder_X_1.stl) | 280 × 216 × 10 | Beam splitter Rotation stage Holder (X axis) (1) (v24) |
| 5 | <img src="docs/images/parts/05_Beam_Splitter_Rotation_Stage_Holder_X_2.png" alt="Beam splitter bracket, stage plate" width="150"> | [Beam splitter bracket, stage plate](stl/05_Beam_Splitter_Rotation_Stage_Holder_X_2.stl) | 80 × 58 × 10 | Beam splitter Rotation stage Holder (X axis) (2) (v15) |
| 6 | <img src="docs/images/parts/06_Beam_Splitter_Rotation_Stage_Plate.png" alt="Beam splitter rotation stage plate" width="150"> | [Beam splitter rotation stage plate](stl/06_Beam_Splitter_Rotation_Stage_Plate.stl) | 30 × 30 × 6 | Beam splitter Rotation state Plate (v6) |
| 7 | <img src="docs/images/parts/07_Interferometer_Pitch_Yaw_Stage_Plate.png" alt="Plate for the interferometer and photodetector holder on the pitch/yaw stage" width="150"> | [Plate for the interferometer and photodetector holder on the pitch/yaw stage](stl/07_Interferometer_Pitch_Yaw_Stage_Plate.stl) | 100 × 80 × 14 | Interferometer Pitch_Yaw stage Plate (v8) |
| 8 | <img src="docs/images/parts/08_Laser_Head_Holder_Plate.png" alt="Laser head holder plate" width="150"> | [Laser head holder plate ¹](stl/08_Laser_Head_Holder_Plate.stl) | 600 × 250 × 10 | Laser Head Holder Plate (v7) |
| 9 | <img src="docs/images/parts/09_Photodetector_Holder.png" alt="Photodetector holder" width="150"> | [Photodetector holder](stl/09_Photodetector_Holder.stl) | 38 × 22.5 × 14 | Photodector Holder (v3) |
| 10 | <img src="docs/images/parts/10_Pitch_Yaw_Stage_Holder_X_1.png" alt="Pitch/yaw stage bracket, x-axis, frame plate" width="150"> | [Pitch/yaw stage bracket, x-axis, frame plate ²](stl/10_Pitch_Yaw_Stage_Holder_X_1.stl) | 179 × 80 × 10 | Pitch Yaw Stage Holder (X axis) (1) (v44) |
| 11 | <img src="docs/images/parts/11_Pitch_Yaw_Stage_Holder_X_2.png" alt="Pitch/yaw stage bracket, x-axis, stage plate" width="150"> | [Pitch/yaw stage bracket, x-axis, stage plate](stl/11_Pitch_Yaw_Stage_Holder_X_2.stl) | 84 × 80 × 12 | Pitch Yaw Stage Holder (X axis) (2) (v18) |
| 12 | <img src="docs/images/parts/12_Pitch_Yaw_Stage_Holder_Y_1.png" alt="Pitch/yaw stage bracket, y-axis, frame plate" width="150"> | [Pitch/yaw stage bracket, y-axis, frame plate ²](stl/12_Pitch_Yaw_Stage_Holder_Y_1.stl) | 179 × 80 × 10 | Pitch Yaw Stage Holder (Y axis) (1) (v31) |
| 13 | <img src="docs/images/parts/13_Pitch_Yaw_Stage_Holder_Y_2.png" alt="Pitch/yaw stage bracket, y-axis, stage plate" width="150"> | [Pitch/yaw stage bracket, y-axis, stage plate](stl/13_Pitch_Yaw_Stage_Holder_Y_2.stl) | 128 × 80 × 12 | Pitch Yaw Stage Holder (Y axis) (2) (v16) |

¹ Adapted from an existing holder plate in the lab. It is usable but not yet optimised.<br>
² Parts 10 and 12 have the same geometry by design.

The commercial parts (Keysight 5517D laser head, Keysight 10780F photodetectors, optics, adjustment stages) and the wafer stage assembly are not my designs. They appear in the figures for context, and their models are not included.

## Repository structure

```text
README.md
LICENSE
stl/                  13 mounting parts, binary STL, unit: mm
docs/images/          beam path figure (SVG and PNG), assembly views, photo
docs/images/parts/    preview image of each part
```

STL files open in the GitHub viewer, Autodesk Fusion or any 3D-printing slicer. STL stores no unit, so choose millimetres when you import a file.

## Licence

[MIT License](LICENSE). It covers my 13 mounting parts, the figures and the text, not the commercial products shown in the figures.

## Author

**Cao Xuan Duong**, Master of Science student in Nanoengineering and Nanoscience, National Taiwan University (NTU)<br>
Advisor: Distinguished Professor Liang-Chia Chen, Precision Measurement / Metrology Lab (PMLab), Department of Mechanical Engineering
