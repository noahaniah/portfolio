# Conveyor control with timers and counter

## Objective
Control a conveyor motor, use a timer to generate box events, and count boxes into batches of 15.

## Logic
- `Motor` runs the conveyor.
- `Box_Timer_On` (TON, 5 s) restarts itself while the motor runs, giving one pulse every 5 seconds.
- `Box_Count` (CTU, preset 15) counts each pulse.
- `Batch_Done` turns on at 15 boxes. `Reset` clears the count.

## Status
In development, shown in simulation mode.

![Ladder program](ladder.png)
