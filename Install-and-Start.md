<img src="https://raw.githubusercontent.com/Jellono/MicroView/main/docs/img/my_microscope.jpg" alt="The microscope on a printed calibration grid" width="360" align="right">

**What you need**

| System | Requirement |
|---|---|
| All | Python 3.12 or later with Tkinter, a USB microscope, a free USB port |
| Windows (tested) | Windows 10 or 11. Python from python.org. |
| Linux (not tested) | `python3-tk`, and your user in the `video` group |
| macOS (not tested) | macOS 12 or later. Python from python.org. Permission to use the camera. |

The [main page](Requirements) has the full list.

The picture shows the microscope on a printed calibration grid.

<br clear="right">

**Windows: use the installer**

You do not need Python for this.

1. Open the [releases page](https://github.com/Jellono/MicroView/releases/latest).
2. Download `MicroView-Setup-<version>.exe`.
3. Run the file. Windows can show the warning "Windows protected your PC", because the installer is not signed. Click **More info**, then **Run anyway**.
4. Connect the microscope with its USB cable.
5. Select **PC Camera** on the screen of the microscope.
6. Start **Micro View** from the Start menu.

**All systems: run from the source**

1. Download or clone this repository.
2. Open a terminal in the `MicroView` folder.
3. Install the packages:
   ```
   python -m pip install -r requirements.txt
   ```
4. Connect the microscope with its USB cable.
5. Select **PC Camera** on the screen of the microscope.
6. Double-click `microview.pyw`.

A tour starts the first time. It shows each feature in turn. Click **Tour** on the toolbar to see it again.

## Get help in the app

- Hold the mouse over a control. A tip with a moving picture shows what the control does.
- Press <kbd>F1</kbd> for help about the control under the mouse.
- Click **Help** for the guide and the list of keys.

![A picture tip](https://raw.githubusercontent.com/Jellono/MicroView/main/docs/img/tip.png)

---

[Home](Home) | [The Main Window →](The-Main-Window)
