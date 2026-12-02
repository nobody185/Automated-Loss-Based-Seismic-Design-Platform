# Automated Loss-Based Seismic Design Platform

The source and desktop application use the numerical model that generated the manuscript's Case A and Case B results.

## Run From Source

1. Install dependencies with Python 3.12. The manuscript checks used OpenSeesPy 3.8.0.0, NumPy 1.26.4, SciPy 1.13.1 and pandas 2.2.2:

```powershell
python -m pip install -r requirements.txt
```

2. Start the application:

```powershell
python gui_app.py
```

You can also double-click `start_platform.bat`.

## Use The Application

- Project Setup validates the project folder, input files, output folder, and Python dependencies.
- Input Files lets you review and edit the CSV inputs without opening a separate spreadsheet tool.
- `Analysis_Parameters.csv` includes `section_type`; use `H` for H/I sections and `R` for rectangular hollow sections.
- H/I sections are read from `Beam_Column_Database_H.csv`; rectangular hollow sections are read from `Beam_Column_Database_R.csv` unless `section_database` is set explicitly.
- `Nonlinear_THA_Parameters.csv` controls nonlinear time-history verification. Use `max_records=0` and `max_steps=0` to process all selected records in full. With `fit_spectrum=1`, the program also saves a scalar spectrum-scaled copy and a 1 g copy of each selected original record. The verification itself scales each time history to the configured PGA.
- Visualization embeds a 3D steel frame view together with plan and elevation views of the selected case or the current project geometry.
- Run and Record can launch the full `main.py` loss-based design workflow, the independent nonlinear THA workflow, or bilingual engineering report generation.
- Output Results previews filter CSV files, pushover data, capacity curves, fragility curves, frame visualization files, nonlinear THA outputs, generated reports, and run logs.
- Exported frame visualization files are saved under `Output/view_diagram` as PNG, PDF, SVG, TIFF, and an HTML preview.

## Reproduce the manuscript cases

The bundled project opens with Case B. Set `case_study` to A or B in `Input/Analysis_Parameters.csv`. The design run loads the corresponding geometry, loads and material properties. In each direction it screens the catalogue against a frequent-earthquake elastic drift limit of 1/250 (0.40%). It evaluates pairs admitted in both directions in order of increasing total steel mass and stops after the requested number pass both ELR limits in both directions: 20% at 0.10 g (DBE) and 40% at 0.22 g (RE). The default is one feasible pair.

- Supply the 22 original waveform components per direction as one-column, 0.01 s samples under `Input/Unscaled_Ground_Motions/Unscaled_FEMA_X_TXT` and `Unscaled_FEMA_Y_TXT`. Names must start with the record sequence number (for example, `RSN829_`). See `Input/Manuscript_Ground_Motions.csv` for the component filenames and number of samples used in each direction. The manuscript's RSN829 Y component uses linear interpolation from the original 0.02 s samples, including both endpoints. Waveform data are local inputs and excluded by `.gitignore`.
- The 3D model uses column P–Δ, the archived nearest-joint diaphragm reference and uniform floor gravity weight and mass across frame joints. Pushover uses rectangular fiber patches. The nonlinear MDOF model uses five Gauss points in each patch direction and two-mode Rayleigh damping. The SDOF model uses the directional MDOF period for its initial stiffness and 5% damping based on the last committed stiffness. Its six IDA intensities are 0.15, 0.31, 0.55, 0.85, 1.25 and 1.80 g.
- An explicit CLI `--direction` with `--case` verifies the published pair in that direction. Omitting `--direction` runs the two-direction search. A blank `case_study` retains the custom single-direction search using the project CSVs. For a project using a different roof dead load, set `roof_dead` in `Load_Parameters.csv` in kN/m². The optional `model_convention=tributary` setting selects a separate diaphragm reference and tributary-area gravity loads for a custom project.
- Run `python -m unittest discover -s tests -v` for numerical regressions, including the manuscript directional periods.

Run either design from the project root. Directional summary files use ELR fractions. `Fliter1_X/Y.csv` contain the individual elastic candidates, `all_combinations_summary.csv` records each directional decision and `Fliter2_X/Y.csv` identify the jointly accepted pair in case-search mode. Running a different case in the same project replaces the directional summary files. Use separate project folders to retain both sets of outputs.

| Case | Column/beam | Direction | DBE ELR | RE ELR |
| --- | --- | --- | --- | --- |
| A | 10/8 | X | 0.0480 | 0.3629 |
| A | 10/8 | Y | 0.0037 | 0.1421 |
| B | 28/24 | X | 0.0276 | 0.3138 |
| B | 28/24 | Y | 0.0129 | 0.2077 |

```powershell
python main.py --case A
python main.py --case B
```

For a single-direction check and the corresponding full-model verification:

```powershell
python main.py --case A --direction 1
python nolinear_time_history_analysis.py --case A --direction 1 --pga 0.10
python nolinear_time_history_analysis.py --case A --direction 1 --pga 0.22
python nolinear_time_history_analysis.py --case A --direction 1 --ida
```

The SDOF run writes the capacity, per-record damage states, fragility fits and ELRs to `Output/Fragility_results_X_direction` or `Output/Fragility_results_Y_direction`. The two PGA-specific response-history commands write to `Output/Nonlinear_Time_History` (the latest run replaces the summary). The six-intensity MDOF IDA uses the capacity and common damage thresholds from the matching SDOF run. It stores the response and fit tables, with ELR as a fraction, in `Output/MDOF_IDA`. For the manuscript MDOF IDA, a high-intensity run that remains unresolved after retrying is recorded as an assumed collapse at 1.25 g or above.

## Build A Windows Folder App

Install dependencies first, including PyInstaller:

```powershell
python -m pip install -r requirements.txt
```

Build:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows.ps1
```

Build with existing sample output copied into the package:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows.ps1 -IncludeSampleOutput
```

The generated application folder will be under `dist\LossBasedSeismicDesignPlatform_v1.4` by default.

For a fresh full rebuild:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows.ps1 -CleanBuild
```

To refresh copied input and sample project files after a build (rebuild the executable after changing Python code):

```powershell
powershell -ExecutionPolicy Bypass -File .\build_windows.ps1 -SkipPyInstaller
```

Building from a clean virtual environment that contains only the packages in `requirements.txt` will usually produce a smaller distributable than building from a full Anaconda base environment.

To build the slim versioned package and place a ZIP file under `dist`:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_slim_windows.ps1 -Recreate -VersionTag v1.4
```
