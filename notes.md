# Notes

## Reference
Ref: https://www.youtube.com/watch?v=6pttmsBSi8M
Tech with Tim

## Commands

### Install python version

uv python 
uv python list
uv python install <version>
uv python uninstall <version>

### Running a script

uv run hello.py
uv run --python 3.9 hello.py
uv run --with rich --with requests --python 3.9 hello.py

### Setup script with requirements and dependencies
uv init --script hello.py --python 3.9.25
uv add --script hello.py "rich"
uv add --script hello.py "requests"

# Notes

## Reference
Ref: https://www.youtube.com/watch?v=6pttmsBSi8M
Tech with Tim

## Commands

## Initialize project

This will initialize git, add .gitignore file, .python-version for default python version, create pyproject.toml for maintaining the requirements and dependencies and README.md

```
uv init

```

## Managing project dependencies

This create virtual environment if not already, add the `requests` module in project toml and downloads the modules in virtual environment.

Also this sync if any manual change in `pyproject.toml` file

```
uv add requests
uv add rich

uv remove requests
uv remove rich

uv sync
```

