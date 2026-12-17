# yq

Read, edit and query YAML (and JSON, XML, TOML) from the command line. This page uses [mikefarah/yq](https://github.com/mikefarah/yq), the Go implementation, which is the one packaged by most Linux distributions and Homebrew. Its syntax differs from the Python `yq` (a jq wrapper); check with `yq --version` if an example misbehaves.

## Reading YAML

### Pretty-print a YAML file

```bash
yq . <file.yaml>
```

### Print the value of one key

```bash
yq '.<key>' <file.yaml>
```

### Print every item of a list as raw strings

```bash
yq -r '.<list>[]' <file.yaml>
```

`-r` drops the quotes around strings, which is what you want when piping into other tools.

### Evaluate an expression against each element of a list

```bash
yq '.<list>[].<field>' <file.yaml>
```

The result is one line per matching element.

## Editing files in place

### Set a key to a value

```bash
yq -i '.<key> = "<value>"' <file.yaml>
```

`-i` edits the file in place; drop it to print the result instead. Quote the value to store a string, or leave the quotes off to store a number or boolean.

### Change a value inside a list item found by a key

```bash
yq -i '(.<list>[] | select(.<name> == "<value>")).<field> = "<new>"' <file.yaml>
```

The parentheses make the selection the target of the assignment.

### Delete a key

```bash
yq -i 'del(.<key>)' <file.yaml>
```

### Append an item to a list

```bash
yq -i '.<list> += ["<item>"]' <file.yaml>
```

Use `*=` instead of `+=` to replace the whole list.

### Add a new key with a nested value

```bash
yq -i '.<key>.<subkey> = "<value>"' <file.yaml>
```

Intermediate maps are created automatically.

## Merging and converting

### Merge two YAML files, second file wins on conflicts

```bash
yq -i eval-all 'select(fileIndex == 0) * select(fileIndex == 1)' <base.yaml> <overlay.yaml>
```

The `*` operator is a deep merge: nested maps are combined key by key.

### Convert YAML to JSON

```bash
yq -o=json . <file.yaml>
```

`-o` also accepts `yaml`, `props`, `xml` and `toml`; `-p` selects the input format when it cannot be guessed from the file name.

### Convert a multi-document YAML file to separate JSON documents

```bash
yq -o=json eval-all '.' <file.yaml>
```

Without `eval-all`, only the first document is processed.

## Anchors, comments and queries

### Preserve anchors and aliases when editing

```bash
yq -i -P '.<key> = "<value>"' <file.yaml>
```

`-P` keeps YAML anchors and aliases intact instead of expanding them.

### Keep comments while editing in place

```bash
yq -i -M '.<key> = "<value>"' <file.yaml>
```

Comment preservation (`-M`) is available since yq v4.14; older versions drop comments on rewrite.

### Select list items matching a condition

```bash
yq '.<list>[] | select(.<field> == "<value>")' <file.yaml>
```

`select` works like jq's: it passes through elements whose expression is truthy.

Commands adapted from the [mikefarah/yq wiki](https://github.com/mikefarah/yq/wiki) by Matthew Farah and contributors, used under its MIT license terms.