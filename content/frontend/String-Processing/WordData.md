---
title: WordData
---

`WordData["word", "property"]` gives the specified property for the English word "word".

- `WordData["word"]` gives a list of full word specifications representing possible uses and senses of "word".
- `WordData[wordspec, "property"]` gives a property for a particular word specification.

## Examples

Get definitions of a word:

```wolfram
WordData["run", "Definitions"]
```

List all word specifications:

```wolfram
WordData["bank"]
```

Get synonyms for a specific sense:

```wolfram
WordData[{"bank", "Noun", "Riverbank"}, "Synonyms"]
```


## Offline fallback

Since WLJS Notebook 3.3.0, `WordData` falls back to local word lists when its cache is empty and the internet connection is unavailable. The fallback is limited to locally available data; it does not guarantee offline access to every word property.

[`ExampleData`](../Misc/ExampleData#offline-fallback) has a corresponding fallback to local example data.

Something isn't working? [Report](https://github.com/WLJSTeam/wljs-notebook/issues) an issue.

Please visit the official [Wolfram Language Reference](https://reference.wolfram.com/language/ref/WordData.html) for more details.
