Micro View is open source under the [MIT license](https://github.com/Jellono/MicroView/blob/main/LICENSE). Contributions are welcome.

## How changes get in

The `main` branch is protected. Only the maintainer, David Libby, can change it.

1. Fork the repository, or create a branch if you are a collaborator.
2. Make your change. Keep one subject for each pull request.
3. Run the tests.
4. Push the branch and open a pull request to `main`.

The full rules are in [CONTRIBUTING.md](https://github.com/Jellono/MicroView/blob/main/CONTRIBUTING.md).

## Set up and test

```
python -m pip install -r requirements-dev.txt
python -m pytest
```

The tests need no microscope and open no window. GitHub runs them on Windows, Linux and macOS for each push and pull request.

## Where things are

| Path | Contents |
|---|---|
| `microview.pyw` | Launcher. Double-click it to start the app |
| `microview/app.py` | The main window, the camera and engine threads, and all tools |
| `microview/help.py` | Tooltips, the guided tour and the Help menu |
| `microview/project.py` | Project files (SQLite) |
| `microview/calibration.py` | Calibration grid PDFs |
| `microview/analysis.py` | Image analysis: edge snap, object count, lens correction, code reader, difference, PDF report |
| `microview/stitch.py` | Live stitching: joins the frames of a moving part into one picture |
| `microview/themes.py` | The colour themes. A new theme is one more entry in `THEMES` |
| `microview/paths.py` | Where the app keeps its files; opening and printing on each system |
| `packaging/` | The Windows installer: `microview.spec` (PyInstaller) and `installer.iss` (Inno Setup) |
| `docs/` | The user manual, the guide that F1 opens, and their pictures |
| `tests/` | Automated tests |

## The Windows installer

GitHub builds `MicroView-Setup-<version>.exe` when the maintainer pushes a version tag, for example `v1.4.0`. The workflow packs the app with PyInstaller, makes the setup program with Inno Setup, installs it, runs `MicroView.exe --self-test`, and publishes it on the [releases page](https://github.com/Jellono/MicroView/releases).

## The project file format

A project (`.mvproj`) is one SQLite database with three tables:

| Table | Contents |
|---|---|
| `meta` | Name, notes, creation date and the settings (as JSON) |
| `files` | One row for each file: name, kind, size, date, note and a small preview |
| `chunks` | The bytes of each file, in pieces of 4 MB |

While a project is open, its files are also unpacked in a temporary work folder, so other programs can open them. The project file is always the master copy.

## Report a problem

Open an [issue](https://github.com/Jellono/MicroView/issues). Say what you did, what you expected and what happened. Attach the file `microview.log`. To find it, click **Project**, then **File locations…**

See the [changelog](https://github.com/Jellono/MicroView/blob/main/CHANGELOG.md) for the changes in each version.

---

[Home](Home)
