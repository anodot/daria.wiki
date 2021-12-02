### Setting Up The Development Environment

Here is how to prepare for contribution to the agent

#### Main Requirement
Python3.10 or higher

#### Installation

```bash
# prepare env
pip3 install virtualenv
python3 -m virtualenv venv --python=$(which python3.10)

# activate env
source venv/bin/activate

# install dependencies and the agent
cd agent
pip install -r requirements.txt
pip install .
```

#### Troubleshooting Installation
During installation of some dependencies a linker errors may occur:
```bash
ld: library not found for -lrrd
```

To resolve this issue, it is needed to install appropriate dev package

```bash
# Debian / Ubuntu
## install the package
apt-get install librrd-dev	

# OSX
## install the package
brew install rrdtool
## export paths for a build (example)
export LDFLAGS="-L/opt/homebrew/Cellar/rrdtool/1.7.2_1/lib"
export CPPFLAGS="-I/opt/homebrew/Cellar/rrdtool/1.7.2_1/include"

# reinstall the package
pip install rrdtool==0.1.15
```

#### Pre-commit Hooks
These hooks allow to automatically check Python code style and prevent not-formatted code submissions

```bash
# install package
pip install pre-commit

# enable hooks
pre-commit install

# disable hooks (if needed)
pre-commit uninstall
```
