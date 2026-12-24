# xetaj

Small Python command for healthcheck lint across Dockerfiles, written so the output can be committed and diffed.

xetaj - healthcheck lint for Dockerfiles, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/xetaj/releases)
- [Wiki](https://github.com/gomyx/xetaj/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/xetaj
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xetaj sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
xetaj [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
xetaj [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
xetaj [pass] instruction #3: the latest tag is mutable and breaks reproducible builds
xetaj [note] instruction #4: a .dockerignore file controls what reaches the build context
xetaj [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
xetaj [pass] instruction #6: build arguments declared before FROM are only visible to FRO
xetaj [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
xetaj [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- main: work in progress.
