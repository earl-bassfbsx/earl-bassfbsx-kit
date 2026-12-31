# earl-bassfbsx-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m earl_bassfbsx_kit.cli --help
```

```python
from earl_bassfbsx_kit.core import EarlBassfbsxTool

tool = EarlBassfbsxTool()
print(tool)
```

## Layout

```
earl_bassfbsx_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 earl-bassfbsx
