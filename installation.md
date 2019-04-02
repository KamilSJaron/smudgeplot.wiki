## Installation of smudgeplot

Here we will cover how to install smudgeplot.
The first step is the same regardless of the type of installation you wish to do - download this repository

```
git clone https://github.com/tbenavi1/smudgeplot
cd smudgeplot
```

### virtual environment installation

This is the safest option right now, because there is no risk that your local packages will interfere with any functionality in smudgeplot (for instance due to different versions of packages). First, create and activate a virtual environment

```
virtualenv -p python3 venv
source venv/bin/activate
```

Now everything you will install will be installed inside of this virtual environment and won't interfere with anything else on your system. Let's install all required packages of smudgeplot

```
pip3 install -r requirements.txt
pip3 install PySAIS==1.0.4
```

the reason why `PySAIS` needs to be installed separately is not completely clear to me, I expect that there will be an issue in the specified dependencies in pip, it might also report a problem in building a wheel, which is something you don't have to worry about. Now we are finally ready to install smudgeplot

```
python3 setup.py install
smudgeplot --version
```

It should hopefully report you the version of installed smudgeplot (if not something got wrong, you can open [an issue](https://github.com/tbenavi1/smudgeplot/issues) and we will look at it).

### global installation

Global installation is almost the same as the installation to virtual environment. You need to install dependencies from pip and then smudgeplot package

```
pip3 install -r requirements.txt
pip3 install PySAIS==1.0.4
python3 setup.py install
```

Just to sure, check that the smudgeplot script works

```
smudgeplot --version
```

### local/cluster installation

Installation might be bit more sneaky, you can either use virtual environment as described above, or you can install the modules locally by adding `--user` flag

```
pip3 install -r requirements.txt --user
pip3 install PySAIS==1.0.4 --user
python3 setup.py install --user
smudgeplot --version
```

it might happen that the `smudgeplot` script will be copied somewhere where your bash is not looking.
Bash looks at all places specifed in environmental variable `PATH`, do check it you can run `echo $PATH`.
If the path to the local script is not there, you might want to add this path to the variable `PATH` or you might just copy the script to one of the paths that are already mentioned in `PATH` variable.

But to be honest, to me virtual environment is still the preferred and more straightforward solution.