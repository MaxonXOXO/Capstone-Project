# Capstone Project: Thermal-Aware Power Budgeting for a Quad-Core RISC-V Processor

An end-to-end, reproducible computational pipeline for thermal-aware power budgeting of a quad-core RISC-V microprocessor on a $10\text{ mm} \times 10\text{ mm}$ silicon die.

Developed for **PDEs, Transforms and Optimization Techniques**.

---

## Repository Structure

```
Capstone-Project/
├── README.md                      # Project overview and instructions
├── .gitignore                     # Git ignore patterns
├── Docs/
│   └── Thermal_Aware_Power_Budgeting_for_a_Quad_Core_RISC_V_Processor.pdf
└── Simulation/                    # Full simulation codebase, models, tests, and figures
    ├── README.md                  # Detailed mathematical and simulation manual
    ├── requirements.txt           # Python dependencies (numpy, scipy, matplotlib, sympy, pytest)
    ├── run.py                     # Automated 6-stage end-to-end simulation runner
    ├── gui.py                     # Interactive Tkinter multi-view thermal dashboard
    ├── run_gui.py                 # Convenience launcher for the live GUI
    ├── src/                       # Physical modeling and mathematical modules
    │   ├── floorplan.py           # Physical constants, floorplan geometry, and grid discretization
    │   ├── power_model.py         # Functional block power dissipation models
    │   ├── thermal_solver.py      # 2D Poisson finite-difference stencil and sparse conduction matrix
    │   ├── modal_verification.py  # Double Fourier sine series modal verification
    │   ├── optimizer.py           # HiGHS epigraph LP formulation for peak thermal minimization
    │   ├── transient.py           # Backward Euler implicit time-stepping transient solver
    │   ├── visualize.py           # 2D/3D publication visualizations and GIF animations
    │   └── sweep.py               # Parametric budget sweeps
    ├── tests/                     # Automated unit test suite (16 tests, 100% passing)
    │   ├── test_thermal.py        # Physical, stencil, and analytical verification tests
    │   ├── test_lp.py             # LP budget conservation and optimality tests
    │   ├── test_transient.py      # Transient stability and convergence tests
    │   └── test_gui_views.py      # GUI multi-view modes and screenshot aspect ratio tests
    └── figures/                   # Generated publication figures and animations
        ├── gui_3d_surface_lp.png      # Live GUI: 3D Surface view (Asymmetric, LP-Optimal, 5.0 W)
        ├── gui_2d_heatmap_uniform.png # Live GUI: 2D Heatmap view (Asymmetric, Uniform, 6.5 W)
        ├── gui_2d_heatmap_lp.png      # Live GUI: 2D Heatmap view (Asymmetric, LP-Optimal, 6.5 W)
        ├── gui_3d_floorplan_lp.png    # Live GUI: 3D Labeled Floorplan view (Asymmetric, LP-Optimal, 5.0 W)
        ├── gui_screenshot.png         # 3-panel multi-view report figure (3:1 aspect ratio)
        ├── fig_case1_uniform.png      # Scenario A uniform heatmap
        ├── fig_case1_lp.png           # Scenario A LP-optimal heatmap
        ├── fig_case2_uniform.png      # Scenario B uniform heatmap
        ├── fig_case2_lp.png           # Scenario B LP-optimal heatmap
        ├── fig_case2_bars.png         # Power allocation grouped bar chart
        ├── fig_sweep.png              # Peak temperature vs. power budget scaling curve
        ├── fig_case2_rotating.gif     # 3D rotating surface animation
        └── ...
```

---

## Documentation

The full project report is available in [`Docs/Thermal_Aware_Power_Budgeting_for_a_Quad_Core_RISC_V_Processor.pdf`](Docs/Thermal_Aware_Power_Budgeting_for_a_Quad_Core_RISC_V_Processor.pdf).

---

## Interactive GUI Showcase

The custom Tkinter dashboard (`Simulation/gui.py`) combines real-time PDE solving, HiGHS linear-programming optimization, and multi-view visualization in a 3-column layout:
- **Left Panel**: Interactive thermal canvas (3D Surface / 2D Heatmap / 3D Labeled Floorplan) stacked above a live per-block **Power Allocation Bar Chart** (Uniform vs. LP-Optimal).
- **Center Control Panel**: Live **Power Budget slider (`1.0 W`–`8.0 W`)**, **Scenario selection** (Symmetric vs. Asymmetric), **View Type switcher**, **Animation mode** (Steady State vs. Transient Playback), block label toggle, and one-click actions (**Run LP Optimizer**, **Show Uniform Allocation**, **Animate Transient (0.5 s)**, **Reset Parameters**).
- **Right Panel**: **Live Results & Diagnostics** (Uniform peak, LP peak, ΔT reduction, total conserved power, LP solve time, status) and **Color & Region Legend**.

### 1. 3D Temperature Surface — LP-Optimal (`5.0 W`, Asymmetric)
![GUI 3D Surface LP-Optimal](Simulation/figures/gui_3d_surface_lp.png)
- **Operating Point**: Asymmetric workload (Cores 0 & 1 active), `P_max = 5.0 W`, **LP-Optimal** mode active.
- **Result**: Peak temperature drops from **328.65 K** (Uniform) to **322.86 K** (LP-Optimal) — a **5.79 K reduction**.
- **What it shows**: Smooth spatial temperature field over the `10 mm × 10 mm` die with centroid labels (`Core 0`–`Core 3`, `L2`) on a fixed `300–360 K` inferno scale, alongside the redistributed power bar chart.

### 2. 2D Planar Heatmap — Uniform Baseline (`6.5 W`, Asymmetric)
![GUI 2D Heatmap Uniform](Simulation/figures/gui_2d_heatmap_uniform.png)
- **Operating Point**: Asymmetric workload raised via the budget slider to `P_max = 6.5 W`, **Uniform Baseline** active.
- **Result**: Peak temperature reaches **337.25 K**, with visible thermal hotspots concentrated around active `Core 0`, `Core 1`, and the shared central `L2` cache.
- **What it shows**: Top-down silicon die floorplan with cyan block outlines clearly delineating each functional region and highlighting how heat concentrates away from the `300 K` perimeter heat sink.

### 3. 2D Planar Heatmap — LP-Optimal (`6.5 W`, Asymmetric)
![GUI 2D Heatmap LP-Optimal](Simulation/figures/gui_2d_heatmap_lp.png)
- **Operating Point**: Same `P_max = 6.5 W` asymmetric workload after clicking **Run LP Optimizer**.
- **Result**: Peak temperature drops from **337.25 K** to **328.91 K** — an **8.34 K reduction** while keeping the full `6.50 W` budget.
- **What it shows**: By capping the thermally isolated central `L2` cache at its architectural floor (`0.30 W`) and balancing power across the four perimeter cores closer to the heat sink, the LP solver eliminates the central hotspot.

### 4. 3D Labeled Floorplan — LP-Optimal (`5.0 W`, Asymmetric)
![GUI 3D Labeled Floorplan LP-Optimal](Simulation/figures/gui_3d_floorplan_lp.png)
- **Operating Point**: Asymmetric workload, `P_max = 5.0 W`, **3D Labeled Floorplan** view with **LP-Optimal** active.
- **Result**: Peak temperature **322.86 K** (`−5.79 K` vs. Uniform `328.65 K`).
- **What it shows**: Extruded 3D slabs for each functional block (`Core 0`–`Core 3` and central `L2`) color-mapped to their steady-state temperatures on the `300–360 K` scale.

---

## Quick Start

### 1. Installation
Ensure Python 3.9+ is installed, then install dependencies:
```bash
cd Simulation
pip install -r requirements.txt
```

### 2. Run the Full Simulation Pipeline
Executes physical modeling, matrix assembly, modal verification, LP optimization, transient analysis, and generates all publication figures:
```bash
python run.py
```

### 3. Launch the Live Interactive Dashboard
Opens an interactive dashboard with live power budgeting slider, 3D surface view, 2D heatmap view, 3D extruded floorplan view, and transient playback:
```bash
python gui.py
```

To render the 3-panel side-by-side screenshot headlessly:
```bash
python gui.py --screenshot
```

### 4. Run Unit Tests
```bash
python -m pytest tests/ -v
```
All 16 unit tests pass with zero failures.
