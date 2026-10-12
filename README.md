# Capstone Project: Thermal-Aware Power Budgeting for a Quad-Core RISC-V Processor

An end-to-end, reproducible computational pipeline for thermal-aware power budgeting of a quad-core RISC-V microprocessor on a $10\text{ mm} \times 10\text{ mm}$ silicon die.

Developed for **PDEs, Transforms and Optimization Techniques**.

---

## Repository Structure

```
Capstone-Project/
├── README.md                      # Project overview and instructions
├── .gitignore                     # Git ignore patterns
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
        ├── gui_screenshot.png     # 3-panel multi-view report figure (3:1 aspect ratio)
        ├── fig_case1_uniform.png  # Scenario A uniform heatmap
        ├── fig_case1_lp.png       # Scenario A LP-optimal heatmap
        ├── fig_case2_uniform.png  # Scenario B uniform heatmap
        ├── fig_case2_lp.png       # Scenario B LP-optimal heatmap
        ├── fig_case2_bars.png     # Power allocation grouped bar chart
        ├── fig_sweep.png          # Peak temperature vs. power budget scaling curve
        ├── fig_case2_rotating.gif # 3D rotating surface animation
        └── ...
```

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
