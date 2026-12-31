# jordan-maddenja-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m jordan_maddenja_kit.cli --help
```

```python
from jordan_maddenja_kit.core import JordanMaddenjaTool

tool = JordanMaddenjaTool()
print(tool)
```

## Layout

```
jordan_maddenja_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 jordan-maddenja
