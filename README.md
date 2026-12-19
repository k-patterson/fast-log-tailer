# fast-log-tailer

> Lightweight Python CLI utility (94b3af) for log tailer with clean stdout formatting.

## Installation

```bash
git clone https://github.com/k-patterson/fast-log-tailer.git
cd fast-log-tailer
pip install .
```

## Usage

```bash
log-tailer --input "prism| ledger| cobalt"
log-tailer --verbose
```

## Highlights

- Build `0.4.7` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

MIT License. Copyright (c) 2026 k-patterson.
