# CLI and Python Usage

## Command-line interface

After installation, run either the console command:

```bash
fmd5sum file1.txt file2.img
```

or the equivalent module entry point:

```bash
python -m fmd5sum file1.txt file2.img
```

Each successful file produces one line containing the hexadecimal checksum,
two spaces, and the input path:

```text
a5d3b47dafc67a8455a614addd4957ad  file1.txt
3ad5d947da67a8575a3abfaadd4547bd  file2.img
```

Output remains in the same order as the input arguments, even when files are
processed concurrently.

## Options

```text
usage: fmd5sum [-h] [-j WORKERS] [-b BLOCKSIZE] files [files ...]

positional arguments:
  files                 Files or wildcard patterns to process

options:
  -h, --help            Show help and exit
  -j, --workers         Number of worker threads (default: up to 8)
  -b, --blocksize       I/O block size in bytes (default: 512 KiB)
```

Both `--workers` and `--blocksize` must be positive integers.

## Wildcard patterns

`fmd5sum` expands wildcard patterns itself, so quoted patterns work consistently
on Windows, macOS, and Linux:

```bash
fmd5sum "images/*.jpg" "images/*.png"
```

Recursive `**` patterns are also supported:

```bash
fmd5sum "data/**/*.bin"
```

Quote patterns when cross-platform behavior matters. On Unix-like shells, an
unquoted pattern may be expanded by the shell before `fmd5sum` receives it.

## Tuning concurrency

```bash
fmd5sum --workers 4 --blocksize 1048576 file1.iso file2.iso
```

Concurrency is applied across independent files. A single file is read by one
worker because standard MD5 has a sequential chaining dependency. The default
worker count is capped at eight and never exceeds the number of input files or
available CPUs.

Increasing the worker count does not always improve performance. Storage speed,
file sizes, cache state, and the number of independent devices usually matter
more than the CPU count.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Every file was processed successfully. |
| `1` | At least one file could not be processed. Valid checksums are still printed. |
| `2` | Command-line arguments were invalid. |

Example for automation:

```bash
if fmd5sum artifact.bin; then
  echo "Checksum completed"
else
  echo "Checksum failed" >&2
fi
```

## Python API

The public functions can be imported directly from `fmd5sum`:

```python
from fmd5sum import md5sum, process_files

checksum = md5sum("path/to/file.ext")
if checksum is not None:
    print(checksum)

status = process_files(
    ["file1.txt", "file2.img"],
    max_workers=4,
    blocksize=1024 * 1024,
)
```

### `md5sum(filename, blocksize=65536)`

- Returns the hexadecimal MD5 digest on success.
- Returns `None` and writes an error to stderr when the file cannot be read.
- Raises `ValueError` when `blocksize` is zero or negative.
- Accepts strings and path-like objects.

### `process_files(files, max_workers=None, blocksize=524288)`

- Prints successful checksums to stdout.
- Prints file I/O errors to stderr.
- Returns `0` when all files succeed or the iterable is empty.
- Returns `1` when at least one file fails.
- Raises `ValueError` for a non-positive worker count or block size.

## Empty files

An empty file is valid and produces the standard MD5 digest:

```text
d41d8cd98f00b204e9800998ecf8427e
```

This is different from a processing failure, which returns `None` from the API
and causes the CLI to exit with status `1`.
