# LAB 65 — Model Notes / ملاحظات النماذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

Educational only. Not tunnel design, not a safety assessment, not code compliance,
not a substitute for a licensed engineer.
تعليمي فقط. ليس تصميم نفق ولا تقييم سلامة ولا مطابقة كود ولا بديل مهندس مرخّص.

## 1. Cover pressure & in-situ stress (simplified, labelled)
Axis depth z0=C+D/2. σv=γ·z at crown (z=C) and axis (z=z0); σh=K0·σv with user
K0 acting on **total** σv in this simplified model (then σ′h=σh−u; K0 is not
applied to effective stress); pore pressure u=γw·Hw hydrostatic from head above axis; effective σ′=σ−u;
cover ratio C/D. No arching/silo effect, no layering, no tectonic stress, no
excavation-induced stress redistribution. Negative effective stress is shown
as-is: it flags physically inconsistent inputs in this model.

## 2. Rock-mass classification Q & RMR
Q=(RQD_nom/Jn)·(Jr/Ja)·(Jw/SRF) (Barton, Lien & Lunde 1974), with Barton's
labelled nominal rule RQD_nom=10 when RQD≤10 (otherwise RQD itself), so Q
does not collapse to zero at very low RQD; every parameter is a
user input range-checked to its published span (RQD 0–100, Jn 0.5–20, Jr 0.5–4,
Ja 0.75–20, Jw 0.05–1, SRF 0.5–400). Q description follows the standard
log-scale bands. RMR is the plain sum of six user-entered **integer** component
ratings (whole rating points; fractional ratings are rejected, so the total
and its I–V class can never disagree)
(R1 0–15, R2 0–20, R3 0–20, R4 0–30, R5 0–15, R6 −12–0) with the standard
I–V class bands; no rating tables are hidden in code. Neither system here sets
support, stand-up time or excavation method; both are screening/teaching only
and do not replace site investigation or face mapping.

## 3. TBM excavation (simplified, labelled)
Face area A=πDe²/4; thrust F=p·A from uniform face pressure only (no shield
skin friction, backup drag or gripper/cylinder detail). Torque T=k·De³ where k
is an empirical user input — published k varies strongly with geology,
cutterhead design and wear, so no default is claimed as universal. Shaft power
P=2πNT/60. Advance while cutting = penetration(mm/rev)·N·60/1000 m/h;
advance_day = pen·N·60/1000×(util/100)×hoursDay m/day. Muck: in-situ A·advance, loose
× bulking factor. Specific energy = P/(A·advance-while-cutting) in kWh/m³
(×3.6 = MJ/m³), i.e. during cutting only, excluding idle/auxiliary loads.

## 4. Segmental lining (simplified, labelled)
Ground pressure, user-selected: (a) Terzaghi-style loosening p=γ·α·D with
empirical loosening coefficient α as a labelled input (loosening height α·D —
a teaching reduction, not Terzaghi's full arching tables or a ground-reaction
curve); or (b) full overburden p=γ·z0. Hoop thrust N=pR, thin-ring hoop stress
σ=pR/t. Bending check is a labelled simplification: ovalisation moment
M=β·p·R² with empirical β input, stress M/S, S=t²/6 per metre. Educational
factor = fck/(hoop+bending). No segment joints, bolts, gaskets, grout pressure,
erection loads, longitudinal effects, reinforcement or crack checks.

## 5. Peck surface settlement (empirical, labelled)
Gaussian trough: i=K·z0 with empirical K input (soil-dependent), excavated
cross-sectional area A=πD²/4 from D (section 1, not De), volume loss VL as a
**percentage of A**: Smax=(VL/100)·A/(√(2π)·i), S(x)=Smax·exp(−x²/2i²),
maximum slope Smax·e^(−1/2)/i at x=i, trough volume (VL/100)·A per metre,
influence shown as ±2.5i. A plausibility warning is shown when i is below the
tunnel radius or Smax reaches 5% of D or 10% of cover. Surface settlement only: no horizontal
strain, building-damage category, consolidation/long-term settlement or
twin-tunnel superposition.

## 6. Goodman groundwater inflow (analytical, limits stated)
Steady flow to a circular tunnel in homogeneous isotropic ground:
Q=2πkH/ln(2H/r) per metre (Goodman et al.), H = head above axis, requiring
**H>r** (water level above the crown); otherwise the calculation is refused,
which keeps ln(2H/r)>ln 2, away from the ln→0 singularity at H=r/2. The chart
sweep likewise starts above H=r and marks the operating H. Total = Q×length. Limits: result is extremely sensitive to k (orders
of magnitude in practice); no discrete joints/fracture flows, no transient
drawdown, no recharge boundary, no lining/grout permeability, no face inflow
concentration. Order-of-magnitude teaching estimate only.

## 7. Tunnel ventilation (simplified, labelled)
Fresh air Q = workers×q_worker + diesel_kW×q_diesel, where both rates are
labelled user inputs to be set from site rules — no code values are embedded.
Velocity v=Q/A_section. Atkinson pressure loss p=R·Q² with user resistance R
(Pa/(m³/s)²); fan power Q·p/η. Excludes blast-fume clearance, silica dust,
heat load, duct leakage, natural ventilation and fan curves.

## 8. Strict convergence CSV
Header must be exactly `time_days,convergence_mm` (a leading UTF-8 BOM is
stripped). Every data row must match a strict decimal grammar in both
columns; time must strictly increase; ranges time 0–100000 d, convergence
−1000–100000 mm; caps 200 KB and 5000 rows are enforced **before** row
processing, and the total time span must be at least 0.001 day (86 s) —
regression over a vanishing span is rejected. Malformed rows are rejected
with 1-based line numbers; nothing is silently coerced or dropped. Editing
the text re-analyses immediately, so no stale KPI/export survives an edit.
Ordinary least squares (computed on the normalised variable u=(t−t̄)/span for
numerical scaling) convergence vs time: slope, intercept, R² (shown as —
when total variance is zero, i.e. constant convergence), residual RMSE and
max |residual|; recent rate = OLS slope of the last ≤5 points;
last-interval rate shown separately. Non-finite regression outputs are
rejected rather than displayed. The built-in sample
is synthetic (generated from 42(1−e^(−t/9))+0.15t, rounded) and labelled as
such in the UI and in CSV/JSON exports (`origin` field, with a human-readable
label in sentences); editing the text or importing a file re-labels the
origin as user-entered. Exports carry a context block (lab, credit,
educational-only, convergence origin), every displayed headline quantity per
section, and an explicit `ERROR` status row for any invalid section instead
of silently omitting it; exporting with invalid sections also warns in the
event log. The formula-injection guard prefixes non-numeric cells starting
with `= + - @` (or tab/CR) with `'`; genuine numbers, including negatives,
are exported untouched.

## Validation & assistant
Every numeric input is range-checked; NaN/Infinity/out-of-range shows a
bilingual error in its section, clears that section's results (no stale
values) and shows — for affected dashboard KPIs. Sections 4–5 also invalidate
when section 1 is invalid. Sabouna AI answers lab/live-data questions locally
from current state (local routing requires lab context, so general questions
with similar words are not hijacked); general questions POST only
{message, project, lang} to the Sabouna service — no local chat history is kept or sent,
no API-key field exists, replies render via textContent, and empty/failed
replies show an honest unavailable message. Final-design/safety/code/support-installation requests are refused locally
with an educational explanation; the guard is context-scoped (a design/safety
intent only counts with tunnel/underground context, checked with plain
substring tests — no greedy regex), so innocent requests such as designing a
logo or asking whether a password is safe are not hijacked. Assistant input
is capped at 2000 characters, sends are single-flight, and the fetch timeout
is always cleared. Worker head-count must be a whole number.
