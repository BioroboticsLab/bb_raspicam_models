# Exit Camera 2025

## INTRODUCTION:

This folder contains the 3D models of the exit camera, used in combination with the code in https://github.com/BioroboticsLab/bb_raspicam.
Bees pass through a channel covered by a glass slide. A Raspberry Pi camera mounted above the channel films them through the glass.

The exit camera consists of 4 custom-designed 3D-printed parts:
1. **Exit cam base**: the channel the bees walk through, with a slot for the glass slide and two mounting tabs.
2. **Cam base**: the upright plate that houses the **Raspberry Pi** and carries the camera above the channel.
3. **Pi cam holder**: holds the **camera module** at the top of the cam base, pointing down at the channel.
4. **Pi cam lid**: covers the Raspberry Pi on the back of the cam base.

The cam base, Pi cam holder and Pi cam lid are the same parts as the camera mount of the 2025 feeder design. The exit cam base reuses that design's mounting interface.

---

## FILES:

| File | Part | Internal file name |
|---|---|---|
| [exit_cam_base.FCStd](exit_cam_base.FCStd) | Exit cam base, FreeCAD source | `exit_cam_base_18-04-2025v5.FCStd` |
| [exported/exit_cam_base.stl](exported/exit_cam_base.stl) | Exit cam base | `exit_cam_base_18-04-2025v5-Body.stl` |
| [exported/cam_base.stl](exported/cam_base.stl) | Cam base | `Feeder_Cam_Base_20-05-2025v15.stl` |
| [exported/pi_cam_holder.stl](exported/pi_cam_holder.stl) | Pi cam holder | `Feeder_Pi_Cam_Holder-04-05-2025v9.stl` |
| [exported/pi_cam_lid.stl](exported/pi_cam_lid.stl) | Pi cam lid | `Feeder_Pi_Cam_Lid-04-05-2025v9.stl` |
| [renders/](renders/) | Rendered views (see below) | |

**Internal versions:** the files were renamed here without dates and version numbers. The last column gives each file's internal lab name; use those names when you refer to a part in lab records.
The FreeCAD source of the cam base, Pi cam holder and Pi cam lid is the internal feeder design file `Feeder__slim_17-05-2025v15.FCStd`, which is not included here.

---

## HOW THE PARTS FIT:

* The exit cam base lies flat. Its two **mounting tabs** (7.6 × 9.5 × 30 mm, 129 mm apart) stick out from one side of the channel.
* The cam base stands upright next to the channel. Its two corner **slots** (8 × 10 mm) slide down over the tabs. A screw goes down through the top of each slot into one of the tab's two holes; the tab has two holes, so there are two possible positions.
* The **Pi cam holder** sits in the notch at the top edge of the cam base, held by two screws from above. Its four posts hold the camera module, hanging over the channel and facing down.
* The **Raspberry Pi** mounts on the back of the cam base and is covered by the **Pi cam lid**.

---

## RENDERS:

### Assembly

These views are rendered from the STL files above, with the parts placed as described in "How the parts fit". The glass slide and electronics are not shown.

<p align="center">
  <img width="420" alt="Assembled exit camera, front view" src="renders/assembly_front.png" />
  <img width="420" alt="Assembled exit camera, rear view with Pi cam lid" src="renders/assembly_rear.png" />
  <br><em>Front view (left) and rear view with the Pi cam lid (right)</em>
</p>

<p align="center">
  <img width="300" alt="Assembled exit camera, side view" src="renders/assembly_side.png" />
  <br><em>Side view: the camera holder overhangs the channel</em>
</p>

<p align="center">
  <img width="640" alt="Cam base, Pi cam lid and Pi cam holder" src="renders/camera_parts.png" />
  <br><em>Camera mount parts: cam base (left), Pi cam lid (top right), Pi cam holder (bottom right)</em>
</p>

### Exit cam base

> **Note:** These renders show an earlier design version (`v0`, 11-04-2025). Only minor changes were made between that version and the `v5` model in this folder.

<p align="center">
  <img width="640" alt="Angled view with glass slide" src="renders/angle_view_glass.png" />
  <br><em>Angled view with the glass slide in place</em>
</p>

<p align="center">
  <img width="640" alt="Rear angled view without glass" src="renders/rear_angle_view.png" />
  <br><em>Rear angled view without the glass slide, showing the channel and mounting tabs</em>
</p>

<p align="center">
  <img width="640" alt="Top view" src="renders/top_view.png" />
  <br><em>Top view</em>
</p>
