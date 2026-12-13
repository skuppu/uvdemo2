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

### Cleanup the dependencies installed in cache

```
# clean one single module
uv cache clean rich     

# Clear unused data and ephemeral environments (Recommended)
uv cache prune

# Wipe the entire cache
uv cache clean
```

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

## Setup to run python notebook

Step 1:
VS Code requires ipykernel to communicate with and execute code inside Jupyter notebooks using your uv virtual environment

uv add --dev ipykernel

Step 2:
Create notebook file `main.ipynb`

Step 3:
Install VS Code extensions Python and Jupyter

Step 4:
Select kernel

Open main.ipynb file and top right corner, click `select Kernel`, select python environment and select current virtual environmnet

Add code 
Hit Ctrl+Alt+Enter to run