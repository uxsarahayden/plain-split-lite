# plain-split-lite

Fast parsing that runs in milliseconds.

## Why

I kept writing the same helper in every project, so I finally cleaned it up and published it.

## Features

- Graceful fallback when a feature is unsupported
- Optional dry-run mode
- Fast startup time

## Getting started

```bash
pip install local-mark
```

## Usage

```python
from local_mark import run

run('input.txt')
```

## Roadmap

- Improve error messages for common mistakes
- Support additional output formats
- Publish prebuilt binaries

## License

MIT
