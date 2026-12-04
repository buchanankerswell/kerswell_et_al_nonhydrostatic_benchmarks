# Key results

Numbers below are pre-fix Barkla2 outputs except where marked 2026-12-04 (minimal-test `b5c9146cf`, rebuilt plugin, scoped 5-run set S1/S2/S25/S7/S3 at Res6/CFL0.5/Z_MID). The fresh set supersedes the old S1/S2/S25/S7/S3 values wherever they conflict. The sink suite has 25 registered runs (`project.mk`, S1-S24 plus the CFL1.0 twin). S1 is the undamped full-feedback run; S2 turns the feedback off. Both sit at Res6, CFL 0.5, kinetic prefactor Z = 4.44e-04 1/s/K. Every number below comes from `simulation/results/*.csv`.

## What the suite shows

The oscillation is a feedback artifact. S1 reaches a domain-wide dynamic pressure range of 2168 MPa at 1.75 Ma and a peak short-wavelength (<20 km) pressure amplitude of 157 MPa. S2 reaches 386 MPa and 0.4 MPa. S1 overshoots the no-feedback reference by 462%. At the peak step, pressure across the model runs from -707 to +594 MPa; S2 stays within -154 to +18 MPa.

Bulk viscosity does not damp it. Implicit bulk viscosity of 1e18-1e20 Pa s and explicit bulk viscosity of 1e19 Pa s leave the short-wavelength oscillation at 165-225 MPa, worse than S1. Explicit 1e20 Pa s crashes at step 1. Every complete bulk run has zero or negative reduction against the undamped control.

Relaxed pressure works. A relaxation time tau of 1-100 kyr (3.156e10-3.156e12 s) cuts the short-wavelength oscillation to 0.3-7 MPa and the largest pressure range to 408-426 MPa, about 80% below S1. Tau of 100 yr cuts 40%; tau of 10 yr still oscillates strongly at 133 MPa. The relaxed runs also complete at Res7 and CFL0.25, where the undamped base case crashes.

The pressure cap works but drifts with resolution. At Res6, Cap1e8 (100 MPa) gives the smallest range (354 MPa, 84% reduction), Cap2e8 gives 555 MPa, and Cap4e8 gives 1229 MPa. The same Cap2e8 gives 350, 555, and 905 MPa at Res5, Res6, and Res7; its short-wavelength oscillation grows from 4 to 48 to 139 MPa.

Finer mesh and smaller time step make the undamped case worse. Res5 shows almost no oscillation (2 MPa, range 350 MPa), Res6 oscillates strongly (2168 MPa), and Res7 crashes at step 0. CFL1.0 completes clean at 344 MPa while CFL0.25 crashes. The undamped solution does not converge under refinement; the relaxed Res7 run does.

Damping barely moves the final 410. At Res6 the final 410 displacement stays near 2.8-2.9 km and the front width near 3.5-3.8 km across almost every damping treatment. The thermal part of the displacement is ~0 km, so the kinetic reaction produces all of it. The 100 kyr relaxed run sits at 3.1 km and the relaxed Res7 run at 3.6 km. Cap2e8 at Res7 ends at 37 /Ma, against 2.3 /Ma at Res6.

Two new figures make the timescales and the trade-off visible. `timescales-sink.png` places the phase transformation time (419 kyr), flow and pressure relaxation (3.14 and 2.75 Ma), the oscillation peak (1.75 Ma), output interval (250 kyr), solver cap (25 kyr), and tau window (10 yr-100 kyr) on one log axis. Tau is shorter than the reaction time and far shorter than viscous relaxation. `relaxed-mean-check-sink.png` shows the compromise: every relaxed run settles near -135 MPa mean dynamic pressure, against -37 MPa for S2 and -57 MPa for S1. That ~100 MPa offset appears in all seven relaxed variants and in no bulk or cap run. A linear filter cannot create it by lag.

## Fresh verification (2026-12-04, minimal-test `b5c9146cf`)

Five Res6 runs, 21 outputs each, scoped postprocess. Largest $\hat{P}$ range / peak lateral p2p / peak short-wavelength / final mean ($\mathrm{MPa}$): S1 `DynpOn` 1889 / 1477 / 125.5 / -33.3; S2 `DynpOff` 393 / 159 / 0.39 / -36.2; S25 `DynpDens` 392 / 158 / 0.38 / -36.3; S7 `Rel3.156e11` 351 / 137 / 0.28 / -36.1; S3 `Bimpl1e19` 1908 / 1522 / 131.3 / -31.6; S5 `Bexpl1e19` (fixed `rhs_div_u` form) 1587 / 1212 / 111.3 / -34.3. All settle to $P = 13\,757.1\;\mathrm{MPa}$ at probe 0 at $5.0\;\mathrm{Ma}$. Findings: S25 reproduces S2 (kinetic term necessary); S7 closes the relaxed-mean offset to $0.1\;\mathrm{MPa}$ and damps below S2; S3 exceeds S1 on every metric (bulk viscosity rejected as damping); S5 mildly mitigates S1 but stays $\sim 280\times$ reference (no damping).

## What is still missing

1. ~~Explain the -100 MPa relaxed mean.~~ Closed 2026-12-04: startup adiabat guard + zero-initialized `relaxed_pressure` bring S7 within $0.1\;\mathrm{MPa}$ of S2 (`notes/feedback-formulation.md`, Fresh verification). Remaining: note the $t = 0$ definitional split (116 vs 94 MPa) in the manuscript methods.
2. Decide the five crashed runs (Bexpl1e20, Bimpl1e19 CFL0.25, Bimpl1e19 Res7, undamped Res7, undamped CFL0.25). Resubmit or drop them from the suite so the figure set is complete.
3. Add no-feedback reference runs at Res5, Res7, CFL0.25, and CFL1.0. Only Res6 has one today, so `displacement-error-sink.png` borrows the Res6 value for Res5 and Res7 points and relative error is undefined across the sweep.
4. Repeat the Cap2e8 Res7 case. Its 37 /Ma final rate may be an unsettled front rather than a sharp one.
5. Re-render the remaining depth-window and mesh panels at fixed display limits and `FIG_DPI=330`.
6. Measure 520 and 660. Postprocessing scores the 410 (olivine-wadsleyite) front only, yet the paper asks about all three discontinuities.
7. Add a community reference case (see `benchmark-design.md`) so the feedback is not tied to our sinking-block setup.
