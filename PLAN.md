# Simfield implementation plan

## Release goal

A visitor can create a traffic disturbance, rewind, fork a run and explain the difference using synchronized playback and measured outcomes. Keep the first experiment simple enough to understand from a single screen. A jam is a possible outcome, never a scripted animation.

## Experiment 01 · Ring road

Begin with a discrete single-lane ring of 240 cells, 40 cars, a speed limit of five cells per tick and no random braking. Place cars six cells apart with speed five. Give each car a stable ID. A tick is a unit of simulated time independent of animation frames.

For each car, read only the previous tick. Count empty cells to its leader, wrapping around the ring. Compute all new speeds before moving any car.

1. Increase speed by the selected acceleration, capped by the speed limit.
2. Clamp to the number of empty cells ahead.
3. Optionally reduce positive speed by one using a seeded slowdown probability. For an explicit brake event, force the selected car to zero for the requested ticks.
4. Advance every car simultaneously by its new speed modulo the road length.

Start the guided run by braking car 0 for three ticks at tick 30. Fork at tick 30 before applying that event. Keep the event in both runs and change acceleration from one to two in the fork. Compare the following 120 ticks. Sweep density and braking duration during development to find clear examples of both recovery and persistent waves. Publish the actual outcomes, including inconclusive ones.

## User experience

- **Observe.** A ring shows direction of travel and marks slow cars with shape as well as color. A position-versus-time plot below it reveals the direction of waves. Select a car to inspect speed, gap and the rule that limited it.
- **Intervene.** Pause, step, play, change playback speed or brake a selected car. Show events on a scrubber. Make all controls keyboard accessible and offer reduced motion.
- **Compare.** Fork at a selected tick, preserve the original and lock both clocks together. Show mean speed, crossings of a fixed line per 60 ticks and the longest consecutive group of cars moving at most one cell per tick, including groups across the wrap boundary.
- **Share.** Export a small JSON recipe and import it offline. Include model version, initial settings, seed, ordered events, fork tick and branch overrides. Explain incompatible versions and invalid parameters.

## Build order and exit criteria

Pair each stage with the [learning goals and journal](docs/learning/README.md). Before implementing a change, predict its behavior. At the end of the stage, record the smallest reproducible example, compare the outcome with the prediction and explain one design decision it informed.

### Learning checkpoints

| Stage | Evidence to add to the journal |
| --- | --- |
| 0 · Runtime | Diagram the Blood-to-browser buffer boundary. Record compiler and linker versions, snapshot comparisons and any WebAssembly blockers. |
| 1 · Engine | Reproduce [the three-car example](docs/learning/001-moving-jam.md) in Blood. Reverse iteration order, compare results and explain why separate read and write buffers matter. |
| 2 · Viewer | Compare the same tick at two rendering rates. Measure frame transfer separately from drawing and check interpolation at the ring boundary. |
| 3 · Branches | Compare direct and restored runs at the same tick. Measure seek time and retained bytes for two checkpoint intervals. |
| 4 · Demo | Compare memory layouts at equal density and matching outputs. Report repeated timings, variability and the bottleneck that most affects the user experience. |

### Delivery milestones

| Stage | Work | Exit check |
| --- | --- | --- |
| 0 · Runtime spike | Pin Blood and build a tiny native and WebAssembly tick function. Test browser loading, buffer transfer and deterministic arithmetic. | The same recipe produces equal state snapshots at ticks 0, 30 and 150. If browser compilation blocks progress, export native traces for viewer development. |
| 1 · Simulation | Implement the ring, synchronous updates, metrics and a headless recipe runner in Blood. | The default unperturbed ring stays uniform. Tests cover one car, full occupancy, wraparound, braking and invalid density. |
| 2 · Viewer | Render on Canvas with a fixed simulation clock and interpolated frames. Add inspection, controls and the time plot. | Pausing freezes the tick. Stepping matches headless output. Changing render speed leaves all metrics unchanged. |
| 3 · Branches | Add checkpoints, deterministic replay, side-by-side timelines and import/export. | A fork without edits remains identical. Editing a branch leaves its parent untouched. Reopening the recipe reproduces both outcomes. |
| 4 · Public demo | Package a local static browser build with guided presets, assumptions, controls, build commands and benchmark results. | A fresh browser can run, rewind, fork and reload a saved experiment without a backend. |

## Engineering constraints

Keep one Blood implementation of the rules. The renderer reads position and speed buffers and sends tick-stamped commands. Use integer arithmetic for state and stable seeded draws keyed by tick and car ID so forks share the same random conditions. Apply events before their named update, breaking ties by recorded sequence number.

Store the initial recipe and periodic snapshots. Seek by restoring the closest earlier checkpoint and replaying events. Begin with a checkpoint every 60 ticks, then tune using measured seek latency and memory. Bound checkpoint storage and preserve the recipe even when snapshots are evicted.

Check conservation of cars, unique occupied cells, speed bounds and cyclic order across generated runs. Compare direct execution with checkpoint replay. Benchmark 40, 1,000 and 10,000 cars at fixed density. Report simulation ticks per second separately from frame time, memory and seek latency. Record hardware, browser, compiler, seed and run length. Treat smooth 60 Hz playback at 1,000 cars as a target to measure.

## Later experiments

Try flocking next to test continuous space and local neighborhoods, then ant trails to test a shared field. Extract common playback code after the second experiment reveals what really overlaps. Defer city simulation, a general engine, multiplayer, hosted accounts and external integrations. Choose a license before distributing implementation code.
