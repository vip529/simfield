# Simfield

A simulation playground for asking “what if?” and watching the answer unfold.

**Status** · Planning only. [Read the implementation plan](PLAN.md).

## First experiment · The phantom traffic jam

Start with evenly spaced cars on a circular road. There are no junctions, lights or lane changes. Tap one car to brake briefly. Does the disturbance disappear, or does a wave of slow cars travel backward around the ring?

Rewind to the moment before braking. Keep the original run, fork a second one, then change how quickly drivers accelerate. Watch both roads at the same simulated time and compare speed, throughput and queue length.

The first release will pair a deterministic Blood simulation with an interactive browser view. Each experiment will include the rules, assumptions and a shareable recipe for reproducing the run. The traffic model is educational and is not calibrated to real roads.

## What you'll learn

Learn systems programming and WebAssembly with Blood by building a traffic simulation whose results survive changes in frame rate, playback direction and runtime.

Explore the [learning goals](docs/learning/README.md) or start with [001 · How does a slowdown travel backward?](docs/learning/001-moving-jam.md).
