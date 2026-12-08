---
title: Diff
---

`Diff[first, second]` returns a representation of the diffs between first and second.

`Diff[first, second, format]` represents the diffs in the indicated format.

Since WLJS Notebook 3.3.0, the resulting `DiffObject` uses a Git-like output view for changes to strings, lists, and files.

## Examples

```wolfram
Diff["hello world", "hello there"]
```

```wolfram
Diff[{1, 2, 3, 4}, {1, 3, 4, 5}]
```

Compare two text files:

```wolfram
Diff[File["before.txt"], File["after.txt"]]
```

## Summary box

Request the summary-box view from the resulting `DiffObject`:

```wolfram
Diff["hello world", "hello there"]["SummaryBox"]
```

See also [`DiffApply`](./DiffApply) for applying a diff to an expression.


Something isn't working? [Report](https://github.com/WLJSTeam/wljs-notebook/issues) an issue.

Please visit the official [Wolfram Language Reference](https://reference.wolfram.com/language/ref/Diff.html) for more details.
