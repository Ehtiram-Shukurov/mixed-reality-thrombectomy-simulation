# Mixed Reality Thrombectomy Simulation

Mechanical thrombectomy is how doctors remove a clot that causes a stroke, using a wire, a catheter and a stent. This Meta Quest 3 app lets you try the steps on a hologram made from a real CT scan. The vessels you steer through come from the same scan.

[![The app running in a room](media/showcase_loop.gif)](https://youtu.be/WMqLV6-o-No)

**[Watch the showcase video (2 min)](https://youtu.be/WMqLV6-o-No)**

It is a prototype for showing the workflow. It is not a medical device, and it has not been tested in a user study.

## What you do in it

1. **Find the clot.** Inject dye. It fills the vessels and stops where they are blocked.
2. **Steer the wire.** Push it with the stick, and twist the tip at each fork to pick a branch. If you pick the wrong one, pull back and try again.
3. **Follow with the catheter.** It takes the same path as the wire.
4. **Open the stent.** It grips the clot.
5. **Pull it out slowly.** Pulling too fast can leave a piece behind, and then you need another pass.
6. **Check and see the result.** Dye flows through again, and you see your time, fluoroscopy time, wrong turns and how careful the pull was.

| | |
|---|---|
| ![Home screen](media/home.jpg)<br>Home: learn the steps or practice a case | ![Dye spreading through the vessels](media/dye.jpg)<br>Dye spreading through the vessels |
| ![Twisting the wire at a fork](media/fork.jpg)<br>Lined up with a branch, ready to push | ![Result card](media/result.jpg)<br>Result card |

You can also grab the model and turn it, slice into the scan with your hand, switch between six scan views, and turn the real room off.

![Slicing the scan by hand and switching views](media/views_loop.gif)

## v1 and now

v1 was our class project in spring 2026. Ezra rebuilt most of the simulation and the interface in November 2026.

**Vessels**

![Vessel view in v1 and now](media/compare_vessels.jpg)

**All organs**

![All organs view in v1 and now](media/compare_organs.jpg)

**X-ray**

![X-ray in v1 and now](media/compare_xray.jpg)

**Pulling the clot out**

![Extraction in v1 and now](media/compare_extraction.jpg)

| | v1 | Now |
|---|---|---|
| Vessels | Colored voxels | Smooth vessel surface with moving blood flow |
| Finding the clot | Shows up when you hold X-ray | Inject dye and see where it stops |
| Forks | Arrows and a percentage | A dial, a preview of the branches, and a short hold to confirm |
| Twisting | Stick only | Stick, or roll the controller |
| X-ray | Changes how the model looks | Also on a separate monitor with three viewing angles |
| After the pull | The run ends | Dye check, and another pass if a piece is left |
| Learning it | Phase names only | Tutorial, three cases, hints on or off |
| Results | Not in the demo | Result card, and a log file for each run |

Everything from v1 is still here: [demo video](media/v1/Demo_Walkthrough.mp4), [report](media/v1/MR_Thrombectomy_Final_Report.pdf), [slides](media/v1/Presentation.pdf), [pictures](media/v1) and [code](https://github.com/Ehtiram-Shukurov/mixed-reality-thrombectomy-simulation/tree/a3302e969858f47c317d28314da40e6b04bc5352).

## How it works

```mermaid
flowchart LR
    A[CT scan] --> B[Ray marched hologram]
    A --> C[Vessel segmentation<br/>TotalSegmentator]
    C --> D[Centerlines<br/>3D Slicer + VMTK]
    C --> E[Smooth vessel surface]
    D --> F[Vessel graph<br/>917 nodes, 7 forks]
    B --> G[Simulation on Quest 3]
    E --> G
    F --> G
```

- **Hologram.** A custom HLSL shader ray marches the CT volume live on the headset, so you can change the density range and the view while it runs. A coarse map of the volume helps it skip empty space.
- **Vessel graph.** The centerlines become a graph, and the wire can only move along it. There is no physics, so the wire can't slip out of a vessel. 99.7% of the 3,226 centerline points fall inside the segmented vessels.
- **Forks.** The twist is compared to each branch in the plane across the vessel, like looking down a pipe. That way one rotation can reach every branch.
- **Dye.** It spreads by distance along the graph from the tip, and it stops at the clot until the vessel is open again.

On a Quest 3 set to 72 Hz, the vessel view ran at a median of 72 fps and the CT view at 48 fps, both while screen recording.

## Controls

| Action | Right controller |
|---|---|
| Push or pull | Stick up or down |
| Twist at a fork | Stick left or right, or roll the controller |
| Inject dye, open the stent | B |
| X-ray | Hold A |
| Change the X-ray angle | Tap the stick |
| Restart | Hold the stick for 2 seconds |

Menus, sliders and the model work with your hands: poke the buttons and pinch to grab.

## Limits

- The scan covers the chest to the upper thighs, so the clot is not in the brain. It shows the steps, not brain anatomy.
- There is one scan, and one clot position for each case.
- On the headset, the X-ray monitor goes blank while dye is running. The dye on the model works.
- The CT view runs below the display's refresh rate.
- Fluoroscopy time is a timer, not a radiation dose. The scoring rules are our own and not clinical data.

## Setup

You need Unity 6000.3.6f1 with Android build support, and a Meta Quest 3.

1. Clone the repo and open it in Unity Hub. The first import takes a while. Meta XR SDK 85.0.0 comes in through the Package Manager.
2. Put the scan files in `Assets/StreamingAssets/`. They are **not in this repo**, and without them the project opens but the simulation won't run.
3. Open `Assets/Scenes/SampleScene.unity`, switch the platform to Android and build.

| File | What it is |
|---|---|
| `series-000003.zip` | CT slices (DICOM) |
| `segmentation.nii.gz.bytes` | TotalSegmentator output, renamed so Android can load it |
| `centerlines_vmtk.json` | Centerline points from 3D Slicer with VMTK |
| `vessel_mesh.bytes` | Smooth vessel surface. Without it, the vessel view falls back to the volume |

The slice count and alignment values are set for our scan, so a different one needs changes in `DicomVolumeLoader.cs` and `CenterlineLoader`.

<details>
<summary>Main scripts (in <code>Assets/Scripts</code>)</summary>

| Script | What it does |
|---|---|
| `DicomVolumeLoader.cs`, `DICOM_Volume_MIP.shader` | Load and ray march the CT volume |
| `CenterlineLoader.cs`, `VesselGraph.cs` | Build the vessel graph |
| `GuidewireSimulator.cs` | Wire movement and forks |
| `CatheterSimulator.cs` | Catheter, and pulling the clot out |
| `ClotTarget.cs` | Cases and clot placement |
| `DyeFlow.cs`, `VesselMeshView.cs`, `VesselGlass.shader` | Vessel surface, blood flow and dye |
| `FluoroController.cs`, `XRayMonitor.cs` | X-ray and the monitor |
| `SimulationManager.cs` | Steps, results and the run log |
| `AppShell.cs`, `StartCard.cs`, `TutorialGuide.cs` | Home screen, menus and tutorial |
| `HapticManager.cs`, `AudioCues.cs` | Vibration and sound |

</details>

## Team

- **Ezra Shukurov**: vessel graph, wire and catheter simulation, X-ray, haptics, interface, and the current version
- **Alex Berg**: DICOM loading, volume rendering and segmentation views

Started as a project for CSCI 5629 at the University of Minnesota.
