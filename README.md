# office-work-pr-minibrowser-done

Working collection for the mini browser-agent experiments.

## Contents

| Path | Description |
| --- | --- |
| `browser-use/` | Voice-agent browser project (`mini.py`, `src/`, `tests/`). Tracked as a git submodule → [kibria-miran/browser-use](https://github.com/kibria-miran/browser-use) |
| `bu-mini-agent/` | Minimal browser agent (`mini.py`). Tracked as a git submodule → [kibria-miran/bu-mini-agent](https://github.com/kibria-miran/bu-mini-agent) |
| `bu-mini/` | Python 3.14 virtualenv used by the agents, including the `browser-harness` entry points. Committed here as-is (venv `.gitignore` bypassed) |
| `repomix-output.xml` | Repomix dump of the codebase, useful for feeding the whole project to an LLM |

## Cloning

```bash
git clone --recurse-submodules git@github.com:kibria-miran/office-work-pr-minibrowser-done.git
cd office-work-pr-minibrowser-done
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Using the virtualenv

`bu-mini` was created with `python3.14 -m venv` and contains absolute paths pointing at the
original machine, so it is best treated as a snapshot. On a fresh machine, recreate it:

```bash
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r browser-use/requirements.txt
```
