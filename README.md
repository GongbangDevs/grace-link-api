## Grace Link API

### Python Setup with pyenv

This project uses Python 3.12.11. We recommend using `pyenv` to manage Python versions.

#### Install pyenv (macOS)

If you don't have pyenv installed:

```bash
brew install pyenv
```

Add pyenv to your shell:

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
```

Restart your terminal or run:

```bash
source ~/.zshrc
```

#### Install Project Python Version

The required Python version is specified in `.python-version`. Install it with:

```bash
pyenv install
```

This will automatically install Python 3.12.11 as defined in the `.python-version` file.

Verify the installation:

```bash
python --version
# Should output: Python 3.12.11
```

### Virtual Environment Setup

Create a virtual environment in the `.venv` directory:

```bash
python -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

### Install Dependencies

With the virtual environment activated, install required packages:

```bash
pip install -r requirements.txt
```

## Development

After completing the setup above, you're ready to start developing. Always ensure your virtual environment is activated before running the application:

```bash
source .venv/bin/activate
```