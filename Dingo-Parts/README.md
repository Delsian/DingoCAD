# Dingo parts

Open a named STEP file in SolidCraft to edit an individual solid. These are imported solids without the original SolidWorks feature history. The 41 source parts are in their local coordinates. Back supports combined is an additional Boolean union using the assembly placement.

STL contains 38 meshes in millimetres, one per design. Each passed paired, oppositely directed edge checks and a positive signed volume check. All 42 STEP files passed Open Cascade validity checks after reopening. These tests do not establish fit, clearances or print settings. The source assembly reader reported three unresolved references. Compare critical dimensions with the original design.

## Before slicing

- Use Back supports combined for the rear. Review contains the separate halves for reference.
- Both servo CAM meshes in Review are unsplit. Use the original SolidWorks split configurations or prepare the bearing split before printing. Insert the bearing before gluing the halves together.
- Follow the project README for materials. It specifies ABS for motor-contact parts and recommends ABS for upper legs. Check stock items such as the acrylic flap and hinge rod against the build before printing.
- Select orientation, supports and quantities in your slicer. Mirrored parts have separate files. Repeated instances share one file.

See parts.csv for export checks and components.csv for the SolidCraft assembly index. Component IDs refer to the recovered session. Occurrences are local counts within each parent, not total print quantities.
