# Shared settings tests

Every Reika component reads its settings the same way: built-in defaults,
then the system file, then the user's, merged key by key. The Rust crate
(`reika-config`, in `reika-comp`) and the C# library (`Reika.Config`, in
`reika-toolkit`) both run these cases, so the two cannot disagree. CI checks
out this repository as `.reika-epoch`; locally the tests find the
`reika-epoch` checkout beside theirs, or `REIKA_EPOCH`.

Each folder is one case:

| File | What |
| --- | --- |
| `case.toml` | What the case expects (below) |
| `defaults.toml` | The component's built-in defaults |
| the layers | The files `layers` names, lowest first; a name with no file is a missing layer, which is skipped |
| `expected.toml` | The merged settings, when loading succeeds |

`case.toml`:

```toml
description = "What the case shows"
version = 2                     # the component's settings version
free-tables = ["keys"]          # tables whose keys are free, by dotted path
layers = ["system.toml", "missing.toml", "user.toml"]
expected = "expected.toml"      # when loading succeeds

[[warnings]]                    # every warning, in any order
kind = "unknown-key"            # or "old-version"
layer = "user.toml"
key = "look.colour"             # unknown-key: the dotted path
# version = 1                   # old-version: the file's version

[error]                         # when loading fails, instead of expected
layer = "user.toml"             # or "defaults"
line = 3                        # 1-based; left out when the error has no place in the file
```

The rules the cases pin down: tables merge key by key, inline tables
included; every other value, arrays and arrays of tables included, replaces
the one below; a key the defaults do not have is a warning, outside free
tables, and still merged; a file with an older `version` is a warning, a
newer one an error; any error stops loading, and names the layer and, for
TOML errors, the line. A type mismatch is not checked here: each component
checks its own types.
