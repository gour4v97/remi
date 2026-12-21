# Contributing

Windows 10/11 and Python 3.11+ are needed to run the apps; the test suite also runs on Linux (Win32 calls are guarded).

```bash
git clone https://github.com/gour4v97/remi.git
cd remi
pip install -e ".[dev]"
pytest
```

Run `ruff check` before opening a pull request against `main`.
