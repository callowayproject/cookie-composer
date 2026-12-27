# Contributing

## Getting started with development

### Setup

There are several ways to create your isolated environment. This is the default method.

Run the following in a terminal:

```
# Clone the repository
git clone https://github.com/coordt/cookie-composer.git

# Enter the repository
cd cookie-composer

# Create a virtual environment with the development requirements. It needs https://docs.astral.sh/uv/
uv sync --all-extras
```

### Run tests

Once setup, you should be able to run tests:
```
uv run pytest
```

## Install Pre-commit Hooks


Pre-commit hooks are scripts that run every time you make a commit. If any of the scripts fail, it stops the commit. You can see a listing of the checks in the ``.pre-commit-config.yaml`` file.

```
pre-commit install
```
