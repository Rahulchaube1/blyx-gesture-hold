# Gesture Hold

![Three-wattled bellbird](https://github.com/Rahulchaube1/blyx-gesture-hold/raw/v0.1.2/editor/icon.png)

Recognize a long press on a logical clock and suppress it after sufficient movement or early release.

Interactive software, games and device clients · framework · 0.1.2

Framework bird: Three-wattled bellbird.

## Drive the workflow

Start with `gesture_hold_start()`. For each event call `gesture_hold_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `gesture_hold_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `gesture_hold_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | down | always | pressed | store_deadline | x |
| pressed | tick | x>=r | held | fire_long_press | r |
| pressed | moved | always | cancelled | suppress_hold | r |
| pressed | up | x<r | idle | fire_tap | 0 |
| pressed | up | x>=r | idle | fire_long_press | 0 |
| held | up | always | idle | release_hold | 0 |
| cancelled | up | always | idle | clear_gesture | 0 |

Phase IDs in order from zero: idle, pressed, held, cancelled.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- down 50 tick 50 up 60
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo gesture_hold@0.1.2
blyxc native-run gesture_hold-demo/main.blyx
```

Install with `nest add gesture_hold@0.1.2` and import `vendor::gesture_hold::gesture_hold`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)


## Editor snippets

Use this extension with the Blyx Language extension. In a .blyx file, type one of the following prefixes and invoke editor completion.

- `gesture_hold_start`
- `gesture_hold_step`
- `gesture_hold_command`
- `gesture_hold_replay`
- `use_gesture_hold`
