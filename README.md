# cedric-lowevfs-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m cedric_lowevfs_kit.cli --help
```

```python
from cedric_lowevfs_kit.core import CedricLowevfsTool

tool = CedricLowevfsTool()
print(tool)
```

## Layout

```
cedric_lowevfs_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 cedric-lowevfs
