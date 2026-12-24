# 001 · How does a slowdown travel backward?

**Stage 1 · Worked example.** The arithmetic below was checked with Python. It provides expected values for the future Blood engine.

## Prediction

Brake the lead car for one tick. Its follower should stop one tick later, even though every car moves only forward or stays still.

## Reproduce

Use 12 cells numbered 0 through 11. Cars A, B and C start at 0, 4 and 8. All speeds start at 3, the speed limit is 3 and acceleration is 1. Turn off random braking. Brake A only on the first update.

For each car, compute `gap = (leader_position - position - 1) mod 12` from the old positions, using a nonnegative remainder. Set the new speed to the smallest of the gap, old speed plus one and the speed limit. Apply the brake override, then move all cars together modulo 12.

| Update | Gaps before | New speeds | Positions after | Stopped car |
| --- | --- | --- | --- | --- |
| 1 | 3, 3, 3 | 0, 3, 3 | 0, 7, 11 | A |
| 2 | 6, 3, 0 | 1, 3, 0 | 1, 10, 11 | C |
| 3 | 8, 0, 1 | 2, 0, 1 | 3, 10, 0 | B |

Triples always use A, B, C order. The stopped position moves from cell 0 to 11 to 10. On update 2, C still sees A at cell 0 even though A moves during that update. If C could read A’s new position early, the result would depend on iteration order.

## Decision and next check

Read a frozen snapshot throughout each tick. Turn these three rows into regression checks and run them in both forward and reverse iteration order. This short trace demonstrates a moving slowdown. It cannot establish whether a jam persists on the larger [guided ring](../../PLAN.md).
