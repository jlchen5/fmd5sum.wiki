# Releases and Deployment

## Current release

Version `0.3.0` is available from:

- [PyPI](https://pypi.org/project/fmd5sum/0.3.0/)
- [GitHub Release](https://github.com/jlchen5/fmd5sum/releases/tag/v0.3.0)

Release artifacts:

| File | SHA256 |
| --- | --- |
| `fmd5sum-0.3.0-py3-none-any.whl` | `a5a9a0ebb76314457aeddf328c56b8e09165318f6885dd0e069fb934941af7b9` |
| `fmd5sum-0.3.0.tar.gz` | `c9fea14f51c8d9189ed12727bb0698566531f02c5916d5cf898790dcf8502d66` |

The wheel is `py3-none-any`, so the same artifact installs on Windows, macOS,
and Linux with Python 3.10 or newer.

## Continuous integration

The `CI` workflow runs on every push and pull request. Its matrix covers:

- Ubuntu, macOS, and Windows
- Python 3.10, 3.12, and 3.14
- Unit tests with a minimum 95% coverage requirement
- Wheel and source distribution builds

The `0.3.0` release passed 17 tests with 100% core coverage.

## PyPI trusted publishing

PyPI publishing uses OpenID Connect instead of a stored password or long-lived
API token. The trusted publisher is configured as:

| Setting | Value |
| --- | --- |
| Owner | `jlchen5` |
| Repository | `fmd5sum` |
| Workflow | `publish-pypi.yml` |
| Environment | `pypi` |

The workflow downloads the wheel and source archive attached to the GitHub
Release and publishes those exact files to PyPI. This ensures GitHub and PyPI
serve identical artifacts.

## Release checklist

1. Update `fmd5sum.__version__` and the documentation.
2. Run the complete test suite.
3. Build and inspect the distributions.
4. Commit the release changes and wait for CI to pass.
5. Create and push the annotated version tag, for example `v0.4.0`.
6. Create a GitHub Release and attach the wheel and source archive.
7. The `Publish to PyPI` workflow runs when the Release is published.
8. Verify the PyPI metadata, hashes, and a clean installation.

Local validation commands:

```bash
python -m pip install -e ".[dev]"
python -m pytest --cov=fmd5sum --cov-report=term-missing
python -m build
```

## Rollback considerations

Published PyPI files cannot be replaced. If a release is incorrect, publish a
new patch version rather than attempting to overwrite the existing files. A
problematic release may be yanked on PyPI while preserving reproducibility for
users who explicitly request it.
