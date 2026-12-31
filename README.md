# canvaslorenayyh-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m canvaslorenayyh_kit.cli --help
```

```python
from canvaslorenayyh_kit.core import CanvaslorenayyhTool

tool = CanvaslorenayyhTool()
print(tool)
```

## Layout

```
canvaslorenayyh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 canvaslorenayyh
