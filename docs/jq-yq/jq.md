# jq

Extract, filter and transform JSON from the command line. `jq` reads a file given as an argument or a stream on stdin; every example below works either way. Install it with your package manager (`apt install jq`, `brew install jq`) or download a static binary from [jqlang.github.io/jq](https://jqlang.github.io/jq/).

## Reading and selecting

### Print the value of one top-level key

```bash
jq '.<key>' <file.json>
```

The key must be quoted because it is a string filter. Use `.["<key-with-dashes>"]` for keys that are not valid identifiers.

### Extract a field from every object in an array

```bash
jq -r '.[].<field>' <file.json>
```

`-r` prints raw strings without quotes, which is what you want when piping into other tools.

### Select objects matching a condition

```bash
jq '.[] | select(.<field> == "<value>")' <file.json>
```

### Print only the keys of an object

```bash
jq 'keys' <file.json>
```

Use `keys_unsorted` to keep the original order.

## Filtering and transforming

### Count the elements of an array

```bash
jq '.<key> | length' <file.json>
```

### Sum a numeric field across all objects in an array

```bash
jq '[.[].<field>] | add' <file.json>
```

`add` on an empty array yields `null`; use `[... ] | add // 0` to get `0` instead.

### Group objects by a field

```bash
jq 'group_by(.<field>) | map({key: .[0].<field>, count: length})' <file.json>
```

The result is an array of `{key, count}` pairs sorted by the grouping field.

### Rename a key in every object

```bash
jq 'map(with_entries(if .key == "<old>" then .key = "<new>" else . end))' <file.json>
```

For a single object, drop the `map(...)`.

## Working with streams and files

### Filter JSON lines (one JSON object per line)

```bash
jq -c 'select(.<field> == "<value>")' <file.jsonl>
```

`-c` keeps the compact one-object-per-line output. For a file that is one big JSON document, read it normally and use `.[]`.

### Read placeholders from shell variables into a filter

```bash
jq -n --arg name "<value>" '{name: $name}'
```

`--arg` passes a string safely (no quoting problems); `--argjson` parses the value as JSON. Inside the filter, `$name` refers to it.

### Merge two JSON files into one object

```bash
jq -s 'add' <file1.json> <file2.json>
```

`-s` (slurp) reads all inputs into an array first; `add` merges the objects. For arrays of objects, use `-s 'add | ...'` after slurping.

### Write filtered output to a file

```bash
jq '.<key>' <file.json> > <output.json>
```

## Exit codes and errors

### Test whether a JSON path exists without printing it

```bash
jq -e '.<key> != null' <file.json> > /dev/null
```

`-e` sets the exit status to 1 when the last output is `false` or `null`, so this works in `if` statements and scripts.

Commands adapted from the [jq manual](https://jqlang.github.io/jq/manual/) by Stephen Dolan and contributors, used under its MIT-style license terms.