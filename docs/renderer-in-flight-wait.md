# Host renderer: skipping the wait for in-flight GPU writes corrupts single frames

Measured on 07 December 2026 on one PC (AMD Radeon RX 7700 XT) with the
renderer's own frame comparison. One switch was changed between two runs of
the same build in the same opening scene. This page records a defect and the
cost of avoiding it with the switch. It is not a fix, and it is not an
acceptance result.

## Background

The game's CPU and its GPU code share one memory on the console. On the PC
the game's "GPU memory" is ordinary host memory that the graphics card cannot
read, so the renderer keeps a copy of each buffer on the card and brings that
copy up to date before the game's command lists run.

The game skins its characters on the GPU. According to the renderer's source,
about eleven compute dispatches per frame write their results through one
view that covers the game's whole 174 MB graphics heap, and the game's own
constants and skinning job records lie in that same heap. While such a
dispatch is still running ("in flight"), the game's CPU already writes the
data for its next submission.

Two behaviours exist for that situation:

- **Default:** no wait. The renderer finds the bytes the game wrote and
  patches them into the card's copy underneath the running dispatch.
- **`VICTORY_LATE_WAIT=1`:** the renderer waits until the dispatches in
  flight have finished and their results have been copied back, and then
  refreshes the copy.

## Measurement

The renderer's frame comparison reads every presented frame back, reduces it
to 640 by 360 pixels and compares each block of 16 by 16 pixels with the same
block in the frame before and the frame after. A block that differs from
both, while those two agree with each other, is counted as a one-frame
difference. It was switched on from 140 to 280 seconds after launch, which
covers the prison yard scene (about 4,000 to 5,100 draws per frame).

| Configuration | Frames watched | Frames with a one-frame difference | Blocks counted |
|---|---|---|---|
| Default, no wait | 1,378 | 175 | 6,215 |
| `VICTORY_LATE_WAIT=1`, wait before the refresh | 1,301 | 0 | 0 |
| `VICTORY_LATE_WAIT=2`, patching kept, wait at each present | 1,499 | 8 | 19 |

Three frames of the default run with many blocks (248, 229 and 199) were
inspected. All three show geometry corruption: for one frame, part of the
player character's shirt is stretched into large flat polygons with straight
edges while the camera and the rest of the character stay in place. The
other frames with differences were counted but not inspected. In the third
configuration the most blocks counted in one frame was 9; those frames were
not inspected.

## Cost of the wait

Single runs, same scene, so these figures show the size of the cost and are
not an acceptance measurement.

| Configuration | Median interval between presented frames after the first 60 s |
|---|---|
| Default, no wait | 66.1 ms |
| `VICTORY_LATE_WAIT=2` | 80.3 ms |
| `VICTORY_LATE_WAIT=1` | 103.8 ms |

In the run with the wait, the waits took 47.3 ms per frame in 7.3 waits per
frame; 6.3 of them were caused by game memory changing underneath shader
writes (last values in that run's log).

## Descriptor heap path, diagnostic baseline

A separate run of the same day with the experimental descriptor switches off
gives the cost of bringing the game's descriptor heaps up to date on the
card. These are medians over 204 frames of one scene. They depend on the
scene and are diagnostic only.

- Sync wall time per frame: 23.20 ms (95th percentile 28.68 ms).
- Pages examined per frame: 199.5.
- Records examined per frame: 408,636.
- Records newly mirrored per frame: 15,126.
- Asking the write tracker: 4.81 ms per frame.
- Reading and comparing the records: 6.31 ms per frame (95th percentile 7.97 ms).
- Making the host records: 10.52 ms per frame.
- Compare stage: 9.15 ms of thread time on all threads per frame.

Every record of every changed page is still examined; no shorter path that
skips records is in use.

## Not established

- A cheaper way to synchronise that is correct. The third configuration
  (patching kept, wait at each present) is a measurement, not a confirmed
  fix.
- Whether heads and faces are affected by the same defect. Frames that show
  a face were not captured.
- One run per configuration. The counts are far enough apart to show the
  effect of the switch, not its exact rate.

## Verification

Evidence: pop watch counts of runs A1, B1 and L2 as the renderer's own log
lines state them, the presented-frame intervals of the same three runs and
the descriptor sync counts of the baseline run, both computed again from
the run logs on 07 December 2026. Three frames of run A1 were inspected as
pictures by a separate inspection step.

Reviewer: GLM 5.4 session orchestrator, who recomputed every number above
from the logs before queueing this page. No second reviewer has signed it
off.
