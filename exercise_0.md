# Exercise 0: Environment and Libraries

## Install Python (latest stable version, preferably 3.9+).

Verify installation by running:

python3 --version 

Python 3.12.3

## Create virtual environment
python3 -m venv venv

## Activate virtual environment

source venv/bin/activate

## Install dependencies

pip install numpy pandas

## Save dependencies to requirements.txt

pip freeze > requirements.txt

## Add a .gitignore

venv/
__pycache__/
*.pyc
.env

## Deactivate Virtual Environment when done

deactivate

## One-line mental model

Create → Activate → Install → Freeze → Commit → Deactivate

## Write and execute a Hello, World! program.

print("Hello World")