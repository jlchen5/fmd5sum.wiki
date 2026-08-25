# Installation

## Requirements

- Python 3.10 or newer
- Windows, macOS, or Linux
- No runtime dependencies outside the Python standard library

Check the active Python version before installing:

```bash
python --version
```

## pipx (recommended for the CLI)

[`pipx`](https://pipx.pypa.io/) installs command-line applications in isolated
environments while keeping their commands available on your PATH.

```bash
pipx install fmd5sum
fmd5sum --help
```

Upgrade an existing installation:

```bash
pipx upgrade fmd5sum
```

## pip

Install from PyPI:

```bash
python -m pip install fmd5sum
```

Upgrade to the latest release:

```bash
python -m pip install --upgrade fmd5sum
```

Install a specific release:

```bash
python -m pip install fmd5sum==0.3.0
```

## Virtual environments

### Windows PowerShell

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install fmd5sum
```

If PowerShell blocks activation, the environment can be used without changing
the execution policy:

```powershell
.venv\Scripts\python.exe -m pip install fmd5sum
.venv\Scripts\fmd5sum.exe --help
```

### macOS and Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install fmd5sum
```

## Conda

From a source checkout:

```bash
conda env create -f environment.yml
conda activate fmd5sum-env
```

The supplied environment installs the project in editable mode together with
the development and test dependencies.

## Install from source

```bash
git clone https://github.com/jlchen5/fmd5sum.git
cd fmd5sum
python -m pip install .
```

For development:

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

## Verify the installation

```bash
fmd5sum --help
python -c "import fmd5sum; print(fmd5sum.__version__)"
```

Both commands should report a working installation. The current release is
`0.3.0`.

## Troubleshooting

### `fmd5sum` is not recognized

The Python scripts directory is not on PATH. Use the module entry point, which
has the same behavior:

```bash
python -m fmd5sum --help
```

### Python is too old

`fmd5sum 0.3.0` requires Python 3.10 or newer. Install a supported Python
version or create a new virtual environment with one.
