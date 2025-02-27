## Pyenv and conda

If you're also using `conda` on your computer, chances are that you will be running into problems as both `conda` (whether installed through `miniconda` or `anaconda`) and `pyenv` might be trying to set the global `python` version and environment. The fix proposed here sets the priority on `conda` when a `conda environment` is activated, else we let `pyenv` choose the `python` version and environment.

### MaxOS and Linux

First, we will ensure higher priority is given to conda by looking at the PATH environment variable. In a command line interface, enter:

```shell
tr ':' '\n' <<< $PATH
``` 
This will print the `$PATH` variable, and you should find both `/Users/username/opt/anaconda3/condabin` and `/Users/username/.pyenv/plugins/pyenv-virtualenv/shims`,
 `/Users/username/.pyenv/shims`and `/Users/username/.pyenv/bin`. If `/Users/username/opt/anaconda3/condabin` is before the three others, nothing needs to be done. If not, open your shell booting script in the `$HOME/` folder, typically the `~/.zshrc` file if you are using zsh (MacOS) or `~/.bashrc` if you are using bash. In the latter, copy the three following lines, cut them and paste them **before the conda part**.

```shell
# pyenv:   To be pasted before the conda stuff
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init --path)"
```

Lastly, disable the base environment of conda in a shell (bash, zsh, etc.). By doing this, conda will require a manual activation/deactivation of an environment before exposing a `python` executable.

```shell
# Execute the following command in a shell to disable the init of env "base"
conda config --set auto_activate_base false

```

If you activate any conda environmnt, you should still be able to see the right python version:

```shell
$ where python
/Users/username/.pyenv/shims/python # pyenv has the hand over python
$ conda activate test # activate a conda environment
$ where python
/Users/username/opt/anaconda3/envs/test/bin/python # conda has the hand over python
/Users/username/.pyenv/shims/python
$ conda deactivate
$ where python
/Users/cyrilmonette/.pyenv/shims/python # pyenv has the hand again
```

>[!NOTE]: If the ```where``` command does not work, use ```whereis``` instead.

The behaviour of conda changed in the following way: it will not expose a python executable by default, but rather only when asked with ```conda activate envName```. Once an environment is activated, your shell will use conda's python in priority (over pyenv on system pythons), but remember to deactivate conda environments (```conda deactivate```) when you want to use pyenv environments (such as in the labs of MICRO-315).

### Windows
Open the environment variables window:

<p align="left">
    <img src="pictures/pyenv/envVariables1.PNG" width="400"/>
</p>

Then click on ```Variables d'environnement…```:

<p align="left">
    <img src="pictures/pyenv/envVariables2.PNG" width="400"/>
</p>

Find the PATH  System Variable, select it then click ```Modifier…```:

<p align="left">
    <img src="pictures/pyenv/SystemPath.PNG" width="400"/>
</p>

Transfer any conda related paths to your User Variable ```Path``` by copying it and adding it to your User ```Path```. On the latter variable, you can slide them all the way to the top. Once done, remove all mentions of conda in your System ```Path``` Variable.

Then, open powershell and type in the following command:

```Shell
conda config --set auto_activate_base false

```

The behaviour of conda changed in the following way: it will not expose a python executable by default, but rather only when asked with ```conda activate envName```. Once an environment is activated, your shell will use conda's python in priority (over pyenv on system pythons), but remember to deactivate conda environments (```conda deactivate```) when you want to use pyenv environments (such as in the labs of MICRO-315).