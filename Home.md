# fmd5sum Wiki

`fmd5sum` is a cross-platform command-line tool and Python library for
calculating standard MD5 checksums. It processes independent files
concurrently, preserves input order, and reports failures through reliable
command exit codes.

The current release is **0.3.0** and supports Python 3.10 or newer on Windows,
macOS, and Linux.

## Quick start

Install the command with `pipx`:

```bash
pipx install fmd5sum
fmd5sum file1.txt file2.img
```

Or install it into the active Python environment:

```bash
python -m pip install fmd5sum
python -m fmd5sum file1.txt file2.img
```

Output follows the familiar checksum format:

```text
d41d8cd98f00b204e9800998ecf8427e  empty.txt
```

## Documentation

- [Installation](Installation): pipx, pip, virtual environments, Conda, and
  source installations on Windows, macOS, and Linux.
- [CLI and Python Usage](fmd5sum): command options, wildcard handling, exit
  codes, API behavior, and examples.
- [Releases and Deployment](Releases-and-Deployment): CI coverage, release
  artifacts, checksums, and PyPI Trusted Publishing.

## Important security note

MD5 is not collision resistant. Use `fmd5sum` for compatibility and
non-adversarial file integrity checks. Do not use MD5 for passwords, digital
signatures, or security-sensitive verification.

## Project links

- [Source repository](https://github.com/jlchen5/fmd5sum)
- [PyPI package](https://pypi.org/project/fmd5sum/)
- [Version 0.3.0 Release](https://github.com/jlchen5/fmd5sum/releases/tag/v0.3.0)
- [Issue tracker](https://github.com/jlchen5/fmd5sum/issues)
