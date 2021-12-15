## Installation via conda

The easiest way is certainly using [conda](https://docs.conda.io/en/latest/miniconda.html), where [smudgeplot package](https://bioconda.github.io/recipes/smudgeplot/README.html#package-smudgeplot) is available. If you have `conda` installed, getting smudgeplot is simply

```
conda install -c bioconda smudgeplot
```

which installs the package to the currently active conda environment. Note that the conda package does not contain the `smudge_pairs` program for more efficient extraction of k-mer pairs. To install `smudge_pairs`, see [tbenavi1/KMC](https://github.com/tbenavi1/KMC).

## Latest commit installation

To install and Smudgeplot, you will need `python3` and `R` with a couple of standard packages. Here are step by instructions to install smudgeplot assuming you have both `python3` and `R` installed already as well as R package `devtools` (the rest of the dependencies are installed automatically).

Download this repository

```
git clone https://github.com/KamilSJaron/smudgeplot
cd smudgeplot
```

The next step will dependent wither it will be a local or global installation.


<!-- ### virtual environment installation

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
smudgeplot.py --version
```

It should hopefully report you the version of installed smudgeplot (if not something got wrong, you can open [an issue](https://github.com/tbenavi1/smudgeplot/issues) and we will look at it). -->

### global installation

You need to install the `smudgeplot` R package for plotting and make sure that some python dependencies (`numpy` and `scipy`) are present.

```
Rscript install.R
pip3 install -r requirements.txt
```

Then you just need to install following two scripts:

```
install -C exec/smudgeplot.py /usr/local/bin
install -C exec/smudgeplot_plot.R /usr/local/bin
```

`smudgeplot.py` is a python script that is the user interface and `smudgeplot_plot.R` is an R script for plotting internally called by `smudgeplot.py`, but accessible to user if desired. To check if the installation is working run

```
smudgeplot.py --version
```

if you see the version of `smudgeplot` printed, everything should be alright.
<!-- Global installation is almost the same as the installation to virtual environment. You need to install dependencies from pip and then smudgeplot package

```
pip3 install -r requirements.txt
pip3 install PySAIS==1.0.4
python3 setup.py install
```

Just to sure, check that the smudgeplot script works

```
smudgeplot.py --version
``` -->

### local/cluster installation

If the R is correctly configured, you should be able to install the R library directly exactly the same as for the global installation.

```
Rscript install.R
```

The python requirements should be installed already, these are very standard libraries that should be available on every cluster. If not, the dependencies can be installed in a [virtual environment](https://docs.python.org/3/tutorial/venv.html).

Finally, you probably won't be allowed to install the script to `/usr/local/bin`, then you can install them somewhere where your console will see it (i.e. on one of the places specified in environmental variable `$PATH`). If you are not sure what I just asked you to do, check [the explanation of veriable PATH on wikipedia](https://en.wikipedia.org/wiki/PATH_(variable)) and [this page](https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix) that says how to change it or perhaps ask someone around. Here is an example with `bin` directory located at your home (`~`)

```
mkdir -p ~/bin
install -C exec/smudgeplot.py ~/bin
install -C exec/smudgeplot_plot.R ~/bin
```

`~/bin` must be mentioned in `PATH`, so if it's not, you can add it by

```
export PATH="$PATH:~/bin" >> ~/.bashrc
source ~/.bashrc
```

Again, you can verify that it works

```
smudgeplot.py --version
```

### Reported errors

In some instances (reported in an virtual machine Ubuntu install in inssue [#94](https://github.com/KamilSJaron/smudgeplot/issues/94#issuecomment-994750535)), there is a strange error popping when plotting.

```
Warning messages:
1: In png(paste0(args$output, "_smudgeplot_log10.png")) :
  unable to load shared object '/home/ubuntu/miniconda3/envs/smudgeplot/lib/R/library/grDevices/libs//cairo.so':
  libXrender.so.1: cannot open shared object file: No such file or directory
2: In png(paste0(args$output, "_smudgeplot_log10.png")) :
  failed to load cairo DLL
```

this seems to be resolved by `conda install -c conda-forge xorg-libxrender`.

<!-- Installation might be bit more sneaky, you can either use virtual environment as described above, or you can install the modules locally by adding `--user` flag

```
pip3 install -r requirements.txt --user
pip3 install PySAIS==1.0.4 --user
python3 setup.py install --user
smudgeplot.py --version
```

it might happen that the `smudgeplot` script will be copied somewhere where your bash is not looking.
Bash looks at all places specifed in environmental variable `PATH`, do check it you can run `echo $PATH`.
If the path to the local script is not there, you might want to add this path to the variable `PATH` or you might just copy the script to one of the paths that are already mentioned in `PATH` variable.

But to be honest, to me virtual environment is still the preferred and more straightforward solution. -->
