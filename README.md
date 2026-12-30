# lazy-scan-lite

Tiny scanning that is easy to read.

## Why

Existing alternatives are fine, but they are heavy for small scripts. This is a lighter option.

## Features

- Optional dry-run mode
- Works with Python 3.9+
- Preserves original file permissions
- Configurable via environment variables or flags

## Getting started

```bash
npm install pico-ping-kit
```

## Usage

```javascript
import pico_ping_kit

pico_ping_kit.process('file.txt', limit=10)
```

## Roadmap

- Speed up the hot path a little
- Improve error messages for common mistakes

## License

MIT
