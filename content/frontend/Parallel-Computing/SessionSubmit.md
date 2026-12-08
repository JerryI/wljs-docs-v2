---
title: SessionSubmit
---

`SessionSubmit[expr]` submits an asynchronous task to evaluate expr in the current session.

Since WLJS Notebook 3.3.0, this form returns control immediately and queues `expr` at the end of the Wolfram Language event loop with a nominal delay of **1 millisecond**. Earlier versions scheduled it one second later. The actual execution time depends on the event loop; do not rely on the old one-second delay.

- `SessionSubmit[ScheduledTask[expr, spec]]` submits a task to evaluate expr in the current session on the schedule defined by spec.

## Examples

```wolfram
SessionSubmit[Print["Hello from background task"]]
```

The queued expression runs when the event loop gets control:

```wolfram
Module[{var = 3, before},
  SessionSubmit[var = 4];
  before = var;
  Pause[0.1];
  {before, var}
]
(* {3, 4} *)
```

For an explicit schedule, use `ScheduledTask`:

```wolfram
SessionSubmit[ScheduledTask[Print[Now], {3}]]
```

To yield through a promise that can be used with `Then` or `Await`, use [`Snooze[]`](../Misc/Snooze). See [asynchronous programming](../Advanced/Asynchronous-programming#microtasks) for event-loop usage.

Something isn't working? [Report](https://github.com/WLJSTeam/wljs-notebook/issues) an issue.

Please visit the official [Wolfram Language Reference](https://reference.wolfram.com/language/ref/SessionSubmit.html) for more details.
