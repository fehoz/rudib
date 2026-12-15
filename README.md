# rudib

Need tree depth for Git repositories without pulling in a framework? rudib does that one job in plain Python.

rudib: compact git utility for tree depth (python)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/rudib/releases)
- [Wiki](https://github.com/fehoz/rudib/wiki)

## Why

Two details cause most bugs here. First, branch names can contain slashes, which look like paths. Second, merged branches are not always deleted on the remote.

## Usage

```sh
python -m rudib input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Default branch names vary between main, master and others.
- Tags can be lightweight or annotated, with different metadata.
- Commit dates and author dates differ after a rebase.

## Install

```sh
pip install git+https://github.com/fehoz/rudib
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Branch names can contain slashes, which look like paths. Merged branches are not always deleted on the remote. Default branch names vary between main, master and others. Tags can be lightweight or annotated, with different metadata. Commit dates and author dates differ after a rebase. Shallow clones hide history that age checks depend on.

## Example report

```
rudib: ref 1: warn - branch names can contain slashes, which look like paths
rudib: ref 2: fix - merged branches are not always deleted on the remote
rudib: ref 3: fix - default branch names vary between main, master and others
rudib: ref 4: ok - tags can be lightweight or annotated, with different metadat
rudib: ref 5: fix - commit dates and author dates differ after a rebase
rudib: ref 6: ok - shallow clones hide history that age checks depend on
rudib: ref 7: ok - branch names can contain slashes, which look like paths
rudib: ref 8: ok - merged branches are not always deleted on the remote
rudib: ref 9: fix - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
