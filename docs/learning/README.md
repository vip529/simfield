# Simfield learning journal

Learn systems programming and WebAssembly with Blood by building a traffic simulation whose results survive changes in frame rate, playback direction and runtime.

## Learning goals

| Area | Skill to demonstrate |
| --- | --- |
| Blood and memory | Explain ownership of current and next state buffers, where allocations occur and when a view becomes invalid. Identify which effects belong outside the simulation tick. |
| WebAssembly | Sketch the native and browser interfaces, document the layout of linear memory and measure the cost of copying a frame versus reading a view. |
| Mathematical modeling | Derive the ring update from local rules. Explain why a slowdown can travel against traffic and which assumptions limit the model. |
| Graphics and replay | Separate fixed simulation ticks from rendering frames. Interpolate across the ring boundary and reproduce an earlier state from a checkpoint. |
| Verification and testing | Formulate conservation, speed and occupancy properties. Test generated inputs and explain what sampled runs cannot establish about every possible state. |
| Performance engineering | Benchmark arrays of structs against separate arrays of positions and speeds. Check identical output before attributing timing differences to layout. |

After the first release, use flocking to study vector math and spatial indexing. Compare parallel and serial updates only after collecting a serial baseline. Use ant trails to study shared state and the consequences of update order.

## Entries

| Entry | Evidence |
| --- | --- |
| [001 · How does a slowdown travel backward?](001-moving-jam.md) | Worked example checked with Python |

## Keeping the journal

Follow the [implementation plan](../../PLAN.md) in order. Copy the [entry template](TEMPLATE.md) to the next numbered Markdown file and add a row above. Keep each note focused on one question. Link the code revision and any raw measurements when available. Record surprising results and failed attempts, including what remains unresolved.
