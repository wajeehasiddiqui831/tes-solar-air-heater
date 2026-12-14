# Thermal energy storage with a solar air heater

# Validation case: Hassan et al. 2023 charging at 0.051 kg/s (draft inputs)
 
Full write-up now lives in the repository folder tes-packed-bed-cfd (docs/04 mesh and time step, docs/05 validation). This file keeps the inputs and the study numbers.
 
All paper numbers below were read from the figures (digitised, about +/-1.5 K); not tabulated by the authors.
 
## Boundary conditions for the SOLIDWORKS run
- Mass flow 0.051 kg/s, top to bottom, constant. Run 18000 s (5 h).
- Inlet temperature: time table from Fig. 4 "TES Inlet" curve (magenta), file inlet_temperature_vs_time.csv. t = 0 at about 08:59, starts 48.5 C, rises to about 77 C at 1 h, peaks about 83.5 C at 2.5-3.5 h, then falls to about 75-78 C at 5 h with fluctuations.
- Initial bed temperature: not given; assumed 25 C (sensitivity 22-30 C). Ambient: Table 4 gives 33.2 C average; outside wall h assumed 8 W/m2K (sensitivity 5-15).
- Porous medium: porosity 0.43; matrix density 2700, cp 720, k 0.3 (assumed); volumetric exchange about 1960 W/m3K at 0.051 kg/s (estimate). Use a separate database item for 0.051 kg/s (the database item is shared between projects).
- Run status: 5 h run at 1 s step on the 208,182-cell mesh started 9 Dec 2026; results not yet analysed.
 
## Experimental data (Fig. 5a, charging, x/L from top; file hassan_fig5a_experimental_charging.csv)
| x/L | 1 h | 2 h | 3 h | 4 h | 5 h |
|---|---|---|---|---|---|
| 0.125 | 49.3 | 58 | 65.5 | 70.2 | 73.5 |
| 0.25 | 44 | 50.5 | 60.5 | 67.5 | 70.3 |
| 0.375 | 37 | 45 | 56.5 | 64 | 68.4 |
| 0.5 | 33.2 | 39 | 52 | 59.3 | 66.4 |
| 0.75 | 31 | 36 | 49 | 55.2 | 63 |
| 0.875 | 29 | 34 | 44.5 | 52.4 | 61.3 |
| 1.0 | 28 | 32.3 | 42 | 51.3 | 59 |
 
## Where the tank axis is in the SOLIDWORKS global coordinates (assembly Assem1)
- Axis: X = 0.29127 m, Z = 0.77574 m (from assembly centre of mass; assembly is axisymmetric).
- PVC outer bottom face is at Y = -0.1507 m. Rock bed: bottom Y = 0.0493 m, top Y = 0.8693 m.
- Axis points for x/L = 0.125, 0.25, 0.375, 0.5, 0.75, 0.875, 1.0 (from top): Y = 0.7668, 0.6643, 0.5618, 0.4593, 0.2543, 0.1518, 0.0543 m.
- Radial check points at Y = 0.6643: X = 0.29127, 0.49127, 0.69127, Z = 0.77574.
 
## Comparison rules
- Compare SOLIDWORKS with the experimental points, not the paper's MATLAB curves. Report differences in K (bias, RMSE).
- Settle mesh, time step and acceptance criteria before comparing. Do not tune inputs to fit and then call it validation.
- Known gaps: distributor plates omitted; thermocouple type in central tube unclear.
- Rock-matrix temperature must be read with "Porous Matrix Temperature", not "Temperature (Solid)".
 
## Mesh and time-step study (smoke case: 0.030 kg/s, 65 C constant inlet, 25 C start, 1 h; fluid temperature in C)
Mesh (10 s step), axis at Y=0.664 / r=0.2 / r=0.4:
- 15,092 cells: 52.59 / 36.29 / 38.57 (repeat run 52.74 / 35.87 / 38.04)
- 208,182 cells (manual 44x72x44, Channels 5/slider 4, Advanced Refinement 2/0/2; 47,738 fluid cells): 61.72 / 49.75 / 36.84
- super-fine (60x100x60 basic; cell count not recorded): 61.77 / 49.90 / 37.43
- 208k vs super-fine differ by at most 0.6 K at any of the nine points. Mesh chosen: 208,182 cells.
 
Time step (208,182 cells):
| Point | 10 s | 5 s | 2.5 s | 10 s -> 5 s | 5 s -> 2.5 s |
|---|---|---|---|---|---|
| Y=0.767 (x/L 0.125) | 64.76 | 64.56 | 64.44 | -0.20 | -0.12 |
| Y=0.664 (0.25) | 61.72 | 59.46 | 58.21 | -2.26 | -1.25 |
| Y=0.562 (0.375) | 50.79 | 46.78 | 44.55 | -4.01 | -2.23 |
| Y=0.459 (0.5) | 38.67 | 35.90 | 34.23 | -2.77 | -1.67 |
| Y=0.254 (0.75) | 28.04 | 27.31 | 26.81 | -0.73 | -0.50 |
| Y=0.152 (0.875) | 26.43 | 26.07 | 25.81 | -0.36 | -0.26 |
| Y=0.054 (1.0) | 25.73 | 25.53 | 25.40 | -0.20 | -0.13 |
| r=0.2 m, Y=0.664 | 49.75 | 44.72 | 44.10 | -5.03 | -0.62 |
| r=0.4 m, Y=0.664 | 36.84 | 37.65 | 39.36 | +0.81 | +1.71 (not monotonic) |
 
- Observed order on the axis 0.5-0.85 (not quite first order). Estimated remaining error: 1-2.8 K at the steepest part of the front for 2.5 s; 0.1-1.3 K for 1 s (derived with Richardson extrapolation, three points only; radial points not extrapolated).
- Solver warning: specified step greater than automatically defined step (end-of-run value about 2.6-2.7 s on the 15k mesh, 1.41 s on the 208k mesh); the auto step depends on flow speed and will be smaller at 0.051 kg/s.
- Cost on 8 cores: 22 min per simulated hour at 2.5 s, so 5 h is about 1.9 h at 2.5 s and about 4.7 h at 1 s.
- Plan: validation at 1 s; sensitivity runs (initial temperature, wall h, exchange coefficient, distributor layer) at 2.5 s and reported as differences.

## Researcher
Wajeeha Siddiqui
