# CVA6 RISC-V SoC — ASIC Physical Design Implementation

A hands-on physical-design implementation study of the **CVA6 RISC-V processor**, covering floorplanning, macro-aware placement, congestion analysis, clock-tree synthesis (CTS), routing, post-route DRC cleanup, and timing closure.

> **Project scope:** This repository documents the implementation process, experiments, engineering decisions, and report-backed results. It is not a claim of silicon fabrication or tape-out.

## Project overview

| Item | Details |
|---|---|
| Design | CVA6 RISC-V processor |
| Technology node | 28 nm |
| EDA flow | Cadence Genus and Innovus |
| Clock target | 1.5 ns (approximately 666.7 MHz) |
| Floorplan dimensions | 950 µm × 916 µm |
| Floorplan area | 850,552 µm² |
| Macro count | 24 |
| Placement focus | Macro-aware floorplanning and `ex_stage_i` congestion/timing |
| Implementation stages documented | Floorplanning, placement, CTS, routing, post-route analysis, timing fixes |

The design contains a substantial mix of sequential and combinational logic. The project work focused not only on running the implementation stages, but also on understanding how macro arrangement, placement constraints, congestion, buffering, and timing constraints affect downstream implementation quality.

## Flow summary

```text
RTL / Constraints
       |
       v
Synthesis (Genus)
       |
       v
Floorplanning & Macro Placement
       |
       v
Standard-Cell Placement
       |
       v
Clock-Tree Synthesis (CCOpt)
       |
       v
Routing
       |
       v
Post-Route DRC / Timing Analysis
       |
       v
Timing ECOs and Final Verification
```

## Floorplanning and placement strategy

The floorplan used dimensions of **950 µm × 916 µm**. Macro placement and the channels between macro groups were important factors because congestion and critical register-to-register paths were observed around the `ex_stage_i` hierarchy.

The documented experiments included:

- Adjusting floorplan dimensions and macro positions.
- Increasing spacing near congested macro groups.
- Comparing partial and soft placement blockages.
- Increasing global-placement congestion effort and detail wire-length optimization effort.
- Evaluating cluster-based placement for `ex_stage_i`.
- Testing module/cell padding and placement-density settings.
- Evaluating physical-aware synthesis as a later experiment.

The reports describe a 20 µm channel between two stacked macro hierarchies in the selected floorplan analysis. A separate experiment added 5 µm of spacing by moving eight macros near a congested region. These are distinct floorplan experiments, not interchangeable descriptions of one setting.

## Placement experiments and decisions

The following table summarizes the main experiments documented across the run notes. Values are included only where the reports provide them.

| Experiment | Change / observation | Reported outcome or decision |
|---|---|---|
| Initial/default placement | Default placement settings | One report records 82.6% core utilization, 0.2% overflow, and a hotspot score of 1.56. |
| Congestion-effort experiment | Increased global congestion effort and detail wire-length optimization effort | Evaluated as an attempt to improve congestion while preserving timing. |
| Macro-channel experiment | Added 5 µm near a congested macro region by moving eight macros | Placement utilization reported as 82.6%; carried forward for further evaluation. |
| Blockage and clock-buffer experiment | Considered soft blockages and stronger clock-path buffering using `eco_add_repeater` | Explored as a congestion and clock-path improvement strategy. |
| `ex_stage_i` module-padding experiment | Applied module padding to the `ex_stage_i` hierarchy | No decisive improvement was established in the recorded results. |
| AOI cell-padding experiment | Applied padding to AOI cells in `ex_stage_i` | Reported no major timing improvement. |
| Placement-density experiment | Set maximum density to 0.6 and enabled global placement density on a database without the extra macro channel | Reported no improvement; the notes record 1.4% overflow and a hotspot score of 30. |
| Cluster-based placement experiment | Grouped `ex_stage_i` cells to reduce distance between related registers | Chosen after longer register-to-register paths and timing violations were observed in the earlier placement experiment. |
| Physical-aware synthesis | Decided to evaluate physical-aware synthesis for this design | Recorded as a subsequent experiment in the run notes. |

### Why `ex_stage_i` received attention

The run analysis identified `ex_stage_i` as a significant contributor to congestion and timing pressure. The notes observed longer register-to-register paths in this hierarchy and proposed keeping related cells closer together to reduce route length. The cluster-based placement decision followed this analysis.

The experiments also showed that a placement change that improves one metric does not automatically improve the others. Congestion, hotspot score, core utilization, transition violations, and timing all need to be considered together.

## CTS and implementation-stage results

The selected placement database was advanced to CTS for further evaluation. The detailed run report records the following stage-level results:

| Stage | Core utilization | Congestion / hotspot | DRCs / notes |
|---|---:|---|---|
| Placement (Iteration 1) | 82.6% | Overflow 0.2%; hotspot 1.56 | Report verdict: database could move forward to CTS. |
| CTS (Iteration 1) | 83.2% | Overflow 0.47% (0.11% H, 0.36% V); hotspot 14.83 | Timing was considered improved enough for later-stage evaluation, but maximum-transition violations remained too high to proceed without attention. |
| Post-CTS (Iteration 1) | 83.6% | Overflow 0.53% (0.11% H, 0.44% V); hotspot 16.39 | Congestion increased relative to placement. |
| Route (Iteration 1) | 100% | Overflow 0.51%; hotspot 18.12 | 40 DRCs; 0 antenna violations reported. |
| Post-route (initial report) | 100% | Overflow 0.51%; hotspot 18.12 | 10 DRCs reported before the subsequent cleanup. |
| After route ECO and manual via cleanup | — | — | DRC verification reported 0 violations. |

**Note:** The 100% utilization values are reproduced from the route/post-route report. They are not presented as a conventional placement core-utilization target. The reports use different stage snapshots and experiments; metrics should be compared only when the stage and run configuration match.

## Post-route DRC cleanup

The post-route report records an initial set of 10 DRCs. The subsequent cleanup notes describe:

- Re-running route ECO with `route_via_with_block_pins_only` enabled.
- Manually addressing wide-metal-jog (WMJ) issues around macro pins.
- Replacing and rotating vias over macro pins.
- Running DRC verification after the cleanup.

The final verification excerpt in the report records **0 DRC violations**. The report also records **0 antenna violations** in the route-stage analysis.

## Timing fixes

The final timing-fix notes describe two path groups:

| Path group | Reported status | Reported WNS | Applied constraint change |
|---|---|---:|---|
| Input-to-output (I2O) | Timing fixed | +0.028 ns | Added a maximum-delay constraint. |
| Default group | Timing fixed | +0.186 ns | Reduced the I/O delay budget from 60% to 40% of the clock period. |

The report explains that the I2O paths required an explicit maximum-delay constraint because the paths did not have valid timing endpoints for the intended closure check. For the default group, the notes identify reset-port-to-register-CDN paths and explain the decision to reduce the I/O delay budget.

These WNS values are the values reported for the corresponding path groups after the documented fixes. They should not be interpreted as a single whole-design WNS value.

## Key engineering takeaways

1. **Macro placement affects both routability and timing.** Macro channels and the location of communicating logic can create local congestion and longer register-to-register routes.
2. **Optimize against multiple metrics.** A run with a favorable timing result can still have unacceptable transition violations or congestion.
3. **Investigate the responsible hierarchy.** The `ex_stage_i` analysis led to targeted placement experiments rather than relying only on broad placement-setting changes.
4. **Treat CTS as a new physical condition.** Congestion and hotspot scores increased in the reported CTS snapshots, so placement-stage metrics alone were not sufficient.
5. **Post-route closure requires detailed physical debugging.** The documented route ECO and via adjustments cleared the remaining reported DRCs.
6. **Timing constraints must represent the intended interface checks.** The final timing-fix notes show why I2O and reset-related default paths needed explicit constraint consideration.

## Repository contents

This README is designed to be the single-file project overview. If you later decide to publish supporting evidence, you can add a separate folder such as:

```text
cva6-physical-design/
├── README.md
└── images/
    ├── floorplan.png
    ├── placement_congestion.png
    ├── cts_congestion.png
    └── final_layout.png
```

Use screenshots that you are permitted to share. Avoid uploading proprietary RTL, standard-cell or macro libraries, technology files, LEF/DEF databases, encrypted files, license information, or complete EDA run directories unless you have explicit permission.

## Tools and concepts

- Cadence Genus — synthesis
- Cadence Innovus — physical implementation
- Floorplanning and macro placement
- Placement optimization and congestion analysis
- Clock-tree synthesis (CCOpt)
- Routing and post-route ECO
- Static timing analysis and timing constraints
- DRC and antenna verification

## Disclaimer

This repository is an educational/project portfolio record of implementation work and report observations. Tool versions, technology collateral, design sources, constraints, and run databases are not included. Results are specific to the documented runs and should not be treated as independently reproducible without the corresponding authorized design and technology files.
