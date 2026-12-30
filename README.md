# quiet-merge-cli

Stats helpers for log processing.

## Why

The goal is a small, predictable tool that is easy to read and easy to test.

## Features

- Safe by default, never overwrites files silently
- Handles spaces in file names
- Exit codes that make sense in CI
- Zero dependencies, single file

## Getting started

```bash
cargo install small-cron-kit
```

## Usage

```rust
$ cat file | small-cron-kit
$ small-cron-kit file --limit 10
```

## Roadmap

- Speed up the hot path a little
- Support additional output formats
- Improve error messages for common mistakes

## License

MIT
