<img src="https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/tab_capture.png" alt="The Capture tab" width="300" align="right">

## Snapshot

Click **Snapshot** on the toolbar, or press <kbd>S</kbd>. The app saves the picture you see.

- **PNG** keeps all detail. **JPG** makes a smaller file.
- **Include marks and scale bar** draws your marks into the saved picture.
- **Also save a copy without marks** saves a second picture with `_clean` in its name.
- **Snapshot in 3 s** gives you three seconds to let go of the microscope.

## Video

Click **Record** on the toolbar, or press <kbd>V</kbd>. Click again to stop and save.

## Camera

**Auto** finds the microscope and does not open a webcam. `1920x1080` shows the most detail.

<br clear="right">

## Time-lapse

1. Type the seconds between pictures.
2. Type the number of pictures.
3. Click **Start time-lapse**.

The app takes the pictures and joins them into a video. Use this for slow changes, such as drying or corrosion.

![Time-lapse](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/img/lapse.gif)

## Focus stacking

A tall part is never sharp from bottom to top in one picture. A focus stack merges the sharp areas of many pictures.

1. Keep the part still.
2. Click **Start focus stack**.
3. Turn the focus slowly from the bottom of the part to the top.
4. Click the button again to finish.

![A focus stack from the sample project](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/sample_32_focus_stack.jpg)

## Height map

After a focus stack, click **Show height map**. The map shows which areas of the part are high (red) and which are low (blue).

![A height map: the left side is low, the right side is high](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/height_map.jpg)

The map shows the order of the heights, not a size in millimetres. Turn the focus from the bottom of the part to the top, or the colours are the wrong way round.

## Stitching

The microscope sees only a few millimetres. Stitching joins many views into one large picture of the part.

1. Put one end of the part below the lens and focus.
2. Click **Start stitching**.
3. Slide the part slowly. Do not turn it, and do not lift it.
4. Look at the map in the top right corner of the picture. It shows the area you have so far, and a frame for the current view.
5. Cover the full area that you want. You can go left, right, up and down in any order.
6. Click **Finish stitching**.
7. Press <kbd>S</kbd> to save the large picture.

![Stitching in progress, with the map in the corner](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/stitching.jpg)

The large picture keeps the calibration of the live picture. So you can measure a distance that is longer than one view.

![A measurement across a stitched picture](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/manual/img/stitched_result.jpg)

The two pictures above show a drawn test board, not a real part.

- If the frame on the map turns red, the app has lost the position. Slide the part back until the frame is in the accent colour again.
- Move slowly: about one quarter of the view each second is a good speed.
- A surface without detail, such as clean glass or plain paper, cannot be stitched.
- Areas that the microscope did not see stay black.
- The largest stitched picture is 64 megapixels. At that size the app finishes by itself.

---

[← Measure and Mark](Measure-and-Mark) | [Home](Home) | [Inspect Parts →](Inspect-Parts)
