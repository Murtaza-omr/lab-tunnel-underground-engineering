# LAB 65 — Test Log / سجل الاختبار

Tunnel & Underground Engineering Lab — مختبر هندسة الأنفاق والمنشآت تحت الأرض
Developer: المطور مرتضى / Developer Mortada · 2026-12-30 14:00 Asia/Baghdad

## Method
20 independent test agents, each covering every section (8 sections + 14-KPI dashboard + Sabouna AI), from different angles: section calculations (1–8), dashboard, Sabouna routing/safety guard, bilingual RTL/LTR, phone 390px, animation v2/performance, edge cases, export CSV/JSON, canvas charts, model honesty/limits, accessibility, front-end security, credit/contact/links, UX, independent recalculation, code quality, repository completeness.

## Default values verified independently
σv axis 420.0 kPa, σh 252.0, u 117.7, Q 2.200, RMR 52, TBM thrust 5,791 kN, advance 13.44 m/day, lining pressure 108.0 kPa, hoop stress 1.080 MPa, Peck Smax 16.11 mm, i 10.50 m, Goodman 3.133 m³/day/m, ventilation 26.40 m³/s, convergence recent rate 0.889 mm/day (labelled synthetic sample).

## Real errors found by the 20 agents and fixed
- Displayed TBM advance equation incomplete; Peck equation missing /100 for VL percent.
- Language-switch event log reversed in both directions; aria-labels not translated (12 canvas, Sabouna buttons, nav); raw CSV origin token inside Arabic sentences.
- Icon hover dead (bob animation overrode hover transform); hero kept drawing off-screen; Sabouna eyes ignored reduced-motion.
- Sabouna safety guard bypassed by natural phrasings and hijacked innocent general questions; greedy regex ReDoS; dead unbounded history; no in-flight guard.
- Goodman guard mathematical only (blow-up near ln singularity, H<r accepted); Peck had no plausibility warning and excavated-area label was misleading.
- Phone: live KPI dashboard below first 390×844 screen.
- CSV: stale dashboard/export after editing without analysing; size/row limits did not stop processing; tiny time-span regression produced Infinity/NaN silently; BOM rejected; R² for constant series misleading; chart title said "measured" for synthetic data.
- Accessibility: CSV file import not keyboard reachable; errors not linked via aria-describedby; CSV textarea label not descriptive/translated.
- Export incomplete (28 rows), invalid sections silently dropped, CSV carried no lab/credit/educational context, formula guard corrupted negative numbers and the "-" unit cell.
- Fractional RMR displayed rounded but classified raw (61 shown as class III); Q missing Barton nominal RQD=10 rule; K0 total-vs-effective definition unstated.
- Canvas: negative axis labels reversed in RTL, physical axes padded below zero, depth increased upward, no operating-point markers (rpm/x/H), Q=0 drawn as a huge misleading bar, fixed margins clipped long labels.

## Re-check
4 re-check agents verified the fixes; two residual items (phone KPI still below fold at 868px, "-" unit cell in CSV) plus small label/axis items were fixed and measured headless: first KPI now at 603–696px within 390×844, hero still animating, no horizontal overflow; csvCell("-") exports "-"; constant-series R² exports explicit null.

## Not tested
Real iPhone rendering (owner's verdict after publishing); live Sabouna general-question service not called from the test environment (routing and honest-failure paths simulated).
