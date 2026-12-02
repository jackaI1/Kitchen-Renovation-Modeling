# Kitchen Renovation Modeling

I modelled a residential kitchen renovation in Blender and AutoCAD so we could compare
the layout, clearances and lighting before building, and refer to the drawings on site.
The cabinets, retained appliances, stonework, hardware and lighting are all in one
editable model.

![Blender model of the kitchen, showing white oak cabinetry, porcelain surfaces and the quartz island](Media/Kitchen_Overview.png)

## Walkthrough

The walkthrough follows the kitchen at eye level, shows selected appliance and drawer
clearances, and ends with a comparison of the lighting options.

https://github.com/user-attachments/assets/2e3ea079-7554-4750-bff1-a47eb61ab4c0

[Download the full-resolution video](Media/Kitchen_Walkthrough.mp4)

## The design

I combined vertically grained white oak cabinetry, white porcelain doors and cladding,
and a quartz island. The retained refrigerator, electric range and Sakura hood are
built into the cabinet and stone layout. The model includes individual cabinet
fronts, working pullout mechanisms, appliance interiors, built-up stone edges,
lighting and a single island waterfall.

The current revision coordinates the selected hood arrangement, a backsplash that
extends below the countertop, the pocket-door pull, a spice pullout left of the
range, a utensil pullout to the right, and a two-bin garbage and recycling pullout.

![AutoCAD interior view of the coordinated kitchen model](AutoCAD/Previews/Kitchen_Interior.png)

*Native AutoCAD model, with the surrounding walls and ceiling hidden.*

![AutoCAD cutaway showing the supported utensil organizer](AutoCAD/Previews/Utensil_Pullout_Cutaway.png)

*Editable organizer parts and supports, shown as a cutaway for inspection.*

## Project files

| File | What it is |
| --- | --- |
| [Blender model](Blender/Kitchen_Renovation.blend) | Editable scene with packed textures, materials, lighting, cameras and mechanisms. |
| [Blender scripts and inspection views](Blender/Support.zip) | Scripts to re-render the walkthrough and check the pullouts, plus generated views. See the [Blender instructions](Blender/README.md). |
| [AutoCAD 3D model](AutoCAD/Drawings/Kitchen_3D.dwg) | Native solids and named assemblies for checking dimensions. |
| [AutoCAD drawing file](AutoCAD/Drawings/Kitchen_Documentation.dwg) | Dimensions, notes and the nine sheet layouts. |
| [AutoCAD drawing set (PDF)](AutoCAD/Kitchen_Coordination_Set.pdf) | Plans, elevations, island details, pullouts, pocket door and stone junctions. |
| [AutoLISP rebuild scripts](AutoCAD/Rebuild/) | Scripts that rebuild the model and drawings in AutoCAD. Read the [CAD notes](AutoCAD/README.txt) first. |
| [Verification record](AutoCAD/Verification.json) | The geometry, dimension, drawing and export checks I ran. |

## Opening the files

Open the Blender scene in Blender 5.2.2 LTS or later. It is organised into editable
collections, and the walkthrough was rendered with Cycles at 1920 × 1080, 24 fps.

The AutoCAD files have 947 native solids in 89 assemblies, 99 dimensions and nine
24 × 18-inch layouts, in inches. Standing in the living room facing the range, the
refrigerator and garage door are on the left and the window is on the right. The 3D
model and the drawing file are separate, so change them together.

The large files are stored with Git LFS. To get them through Git:

```sh
git lfs install
git clone https://github.com/jackaI1/Kitchen-Renovation-Modeling.git
cd Kitchen-Renovation-Modeling
git lfs pull
```

## How I checked it

I checked the models numerically, ran travel checks on the pullouts and pocket door,
and audited the AutoCAD drawings. `AutoCAD/Verification.json` records 72 native
checks with zero audit errors. I also inspected the rendered views and exported
sheets by eye. The Blender pullout check can be re-run with the scripts in
`Blender/Support.zip`; see the [Blender instructions](Blender/README.md).

This is a design and coordination study, not a fabrication release. The actual hood,
final stone templates, hardware and field dimensions need to be confirmed before
ordering or building.

## Licence

This repository holds project outputs only. Reference photos, architectural
attachments, emails and the property address are left out. The AutoCAD files were
made with an education licence; the [CAD notes](AutoCAD/README.txt) cover licensing
and file details. No open-source licence is offered for these files.
