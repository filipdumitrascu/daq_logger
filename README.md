# daq_logger

A simulated data acquisition and logging system in **LabVIEW**. It generates measurements
periodically, collects them in a state machine, writes them to disk in batches (ASCII or binary)
and shows the system's status live, with three loops running in parallel and synchronized
through a queue, a notifier and a semaphore.

Demo video: *(link here)*, or `demo.mp4` in this repository.

## Architecture

```
 Producer loop ──Queue (Measurement)──▶ Consumer / state machine ──Notifier (string)──▶ Monitor loop
 every 200 ms                           Idle → Acquiring → Logging → Stopping            Status indicator
                                                 │
                                         Semaphore ▼
                                      Write Measurements.vi → file (ASCII or binary)
```

## Project structure

| File | What it is |
|---|---|
| `Main.vi` | top-level VI: the three parallel loops, the queue, notifier and semaphore, and error handling at the end |
| `Write Measurements.vi` | subVI that opens the file, writes a batch of measurements in the chosen format and closes it; exposes `error in` / `error out` |
| `typedefs/Measurement.ctl` | cluster: Timestamp (DBL), Value (DBL), Channel ID (enum); the element carried by the queue |
| `typedefs/State.ctl` | enum of the state machine's states: Idle, Acquiring, Logging, Stopping |
| `typedefs/FileFormat.ctl` | enum: ASCII or Binary, read by the writing subVI |

## The three loops

- **Producer:** every 200 ms builds a `Measurement` (tick count as timestamp, a random value
  between 0 and 100) and enqueues it. It stops when the Stop button is pressed.
- **Consumer / state machine:** a case structure over the `State` enum, with shift registers for
  the current state and the accumulated measurements. In **Acquiring** it dequeues measurements
  and appends them to the batch; at **10 measurements** it moves to **Logging**, writes the batch
  to disk, empties it and goes back to Acquiring. When the queue is released it moves to
  **Stopping**.
- **Monitor:** waits on the notifier and shows the latest message on the front panel.

## Synchronization

| Mechanism | Used for |
|---|---|
| **Queue** of `Measurement` | producer-consumer hand-off: every measurement is consumed exactly once |
| **Notifier** of strings | broadcasts status messages to the monitor: "Acquiring started", "Logging done", "Stopped" |
| **Semaphore** of size 1 | guards the file write, so the design stays safe if a second writer is added |

## Shutdown sequence

Pressing **Stop** ends the producer and releases the queue. The consumer's next dequeue fails,
which forces the state machine into **Stopping**: it sends "Stopped" and exits. Releasing the
notifier then ends the monitor loop, the semaphore is released, and a final error handler checks
that nothing unexpected happened. Every loop stops cleanly, without polling flags.

## Front panel

- **Stop:** starts the shutdown sequence.
- **FileFormat:** choose ASCII or Binary before running.
- **Measurement:** the last measurement taken from the queue.
- **Status:** the last message received through the notifier.

## Output formats

- **ASCII:** the values are extracted from the batch and written as text with three decimals
  (`Array To Spreadsheet String` with `%.3f`, then `Write to Text File`).
- **Binary:** the array of values is written directly with `Write to Binary File`.
