![Marks on the picture](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/measure_tools.png)

<img src="https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/tab_measure.png" alt="The Measure tab" width="300" align="right">

1. Press <kbd>Space</kbd> to freeze the picture. This stops shake.
2. Click a tool.
3. Draw on the picture.

- The coloured squares set the colour of the next mark.
- **Undo** (<kbd>Ctrl</kbd>+<kbd>Z</kbd>) removes the last mark.
- **Clear marks** (<kbd>Delete</kbd>) removes all marks.
- **Copy values** copies all measurements, ready to paste into a spreadsheet.
- **Show sizes in** changes the unit: mm, µm, in or mil. Existing marks change too.

<br clear="right">

## The tools

| Tool | How to draw | Example from the sample project |
|---|---|---|
| **Distance** (<kbd>D</kbd>) | Drag from one edge to the other. Hold <kbd>Shift</kbd> to keep the line straight. | ![Distance](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_19_measure_distance.jpg) |
| **Rectangle** | Drag from corner to corner. Shows width, height and area. | ![Rectangle](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_20_measure_rectangle.jpg) |
| **Circle** | Start at the centre and drag to the edge. Shows diameter and area. | ![Circle](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_21_measure_circle.jpg) |
| **Angle** | Click three points: one end, the corner, the other end. | ![Angle](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_22_measure_angle.jpg) |
| **Area** | Click around a shape. Double-click or press <kbd>Enter</kbd> to finish. Shows area and perimeter. | ![Area](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_23_measure_area.jpg) |
| **Arrow** and **Note** | Arrow: drag toward the detail, then type a label. Note: click a spot and type. | ![Arrow and Note](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_24_arrow_and_note.jpg) |
| **Pan** (<kbd>P</kbd>) | Drag to move the picture when you are zoomed in. | |

## Snap to edges

Tick **Snap to edges**. The ends of a new Distance then jump to the nearest sharp edge along the line. You do not need to hit the edge exactly, and two people get the same result.

## Check a size against a tolerance

1. Calibrate the picture.
2. Type the size the part must have in **Nominal**.
3. Type the allowed difference in the **±** box.
4. Draw a Distance.

The mark shows **OK** in green, or **OUT** in red with the difference. When you log a result on the Inspect tab, the notes get the number of measurements inside the tolerance. Empty the Nominal box to stop the check.

![A size inside the tolerance and a size outside it](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/tolerance.jpg)

## Count objects

Click **Count objects**. The app freezes the picture, finds the separate objects and outlines each one with its area. The status line shows the number and the mean area. **Copy values** copies the list for a spreadsheet.

![Eight objects, each with its area](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/count_objects.jpg)

- The objects must be clearly darker or brighter than the background.
- Objects that touch count as one object.
- At most 300 objects are marked, the largest first.

## Use the same marks on the next part

1. Put the marks on a good part.
2. Click **Save marks…** and give the file a name.
3. Put the next part below the lens.
4. Click **Load marks…** and select the file.
5. Move the part until the marks fit.

Each mark measures the new part, and a tolerance is checked again.

## Correct the lens

A cheap lens bends straight lines near the edge of the picture. Sizes near the edge are then wrong.

1. Print a calibration grid.
2. Put the grid below the lens, in focus. The lines must go across the full picture.
3. Click **Correct lens from grid**.
4. Calibrate again.

The app finds the bend and straightens the live picture from then on. **Lens correction off** shows the picture as the camera gives it.

![The grid before and after the lens correction](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/lens_correction.jpg)

*The pictures of this section show drawn test scenes, not real parts.*

## Guides

The guides help you judge size and position. The picture shows all three.

- **Scale bar** shows the real size on screen and in saved pictures.
- **Crosshair** (<kbd>C</kbd>) marks the exact centre.
- **Grid** (<kbd>G</kbd>) draws evenly spaced lines, in real units after you calibrate.

![Scale bar, crosshair and grid](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_26_guides_scale_bar_crosshair_grid.jpg)

---

[← Calibrate](Calibrate) | [Home](Home) | [Save Pictures and Videos →](Save-Pictures-and-Videos)
