> **Windows:** the [installer](Install-and-Start) includes Python and all packages. The lists below are for a start from the source.

## All systems

| Item | Requirement |
|---|---|
| Python | Version 3.12 or later, with Tkinter |
| Python packages | `opencv-python-headless`, `numpy`, `pillow` (installed from `requirements.txt`) |
| Microscope | A USB microscope that the system shows as a camera (UVC). See [Microscope](Home#the-microscope). |
| USB | One free USB port. Connect the microscope directly, not through a hub. |
| Screen | 1440 x 900 or larger is recommended |
| Disk space | About 150 MB for Python packages, plus space for your pictures and videos |

## Windows (tested)

- Windows 10 or Windows 11, 64-bit.
- Python from [python.org](https://www.python.org/downloads/). This installer includes Tkinter.
- A PDF program, to print the calibration grids. Microsoft Edge is sufficient.
- No driver is necessary. Windows shows the microscope as the camera "HD video".

## Linux (not tested)

- A desktop with X11 or Wayland.
- Tkinter for your Python. On Debian and Ubuntu: `sudo apt install python3-tk`
- Permission to use the camera. On most systems your user must be in the `video` group: `sudo usermod -aG video $USER`, then log out and in again.
- `xdg-open`, to open folders, reports and the guide. Most desktops have it.
- CUPS (`lp`), to print the calibration grids directly. Without it, open the PDF and print from the viewer.

## macOS (not tested)

- macOS 12 or later.
- Python from [python.org](https://www.python.org/downloads/). This installer includes Tkinter. The Python of Homebrew needs `brew install python-tk`.
- Permission to use the camera. macOS asks at the first start. You can change it in **System Settings > Privacy & Security > Camera**.

GitHub runs the automated tests on Windows, Linux and macOS. Those tests open no window and use no camera. Only Windows was used with a real microscope. See [macOS and Linux](Requirements#known-limits-on-macos-and-linux) for known limits.

## Known limits on macOS and Linux

The app has code for macOS and Linux, but it has **not been tested** on them with a microscope. Windows is the only tested system.

- Settings and log go to `~/Library/Application Support/MicroView` (macOS) or `~/.config/MicroView` (Linux).
- Linux: "Auto" finds the microscope by its USB ID.
- macOS: the system asks for permission to use the camera at the first start. The camera list shows "Camera 0" to "Camera 3", because macOS gives no names. "Auto" uses the first camera.
- The buttons and fonts can look different from the pictures in the guide.

Please open an issue to report what works and what does not.

---

[Home](Home) | [Install and Start →](Install-and-Start)
