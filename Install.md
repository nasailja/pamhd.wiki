# Introduction

The following is a sequence of `commands` and their explanations of how to install PAMHD. The commands should be copied and pasted into a terminal. It is assumed that each command succeeds, if not you should probably **not** continue with the rest of the commands and instead figure out why the command failed. You can request help by creating a new issue at <https://github.com/nasailja/pamhd/issues/new>.

These instruction require that [git](http://git-scm.com) and [mercurial](http://mercurial.selenic.com) are installed. A C++11 compiler is also required such as GCC-4.7 or later. Also make sure that `$HOME/bin` is in your `PATH` environment variable and `$HOME/lib` is in your `LD_LIBRARY_PATH` environment variable (for example in bash do a `echo "export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH" >> $HOME/.bashrc`, similarly for PATH and then log out and log back in).

# Installing prerequisites

As all of the prerequisites are not available in package repositories these instructions install them all into your home directory. This also allows better control of the versions to download/install. If a package is available via the system's package manager you can edit paths to the install location of the package in the makefile.

## Header-only prerequisites

```bash
mkdir -p $HOME/libraries &&
cd $HOME/libraries &&
git clone https://gitorious.org/dccrg/dccrg.git &&
git clone https://github.com/marcel-goldschen-ohm/EigenLab.git &&
hg clone https://bitbucket.org/eigen/eigen &&
git clone https://github.com/nasailja/gensimcell.git &&
git clone https://github.com/louisdx/cxx-prettyprint.git
```

Use the C++11 brach of dccrg:
```bash
cd dccrg &&
git checkout -b remotes/origin/c++11
```


## Prerequisites requiring compilation (work in progress)

Some versions of Open MPI are known not to work, check the README file in the root directory of PAMHD. If you don't have a supported version of MPI, install one into your home directory:

### Open MPI

```bash
cd $HOME &&
wget http://www.open-mpi.org/software/ompi/v1.8/downloads/openmpi-1.8.2.tar.bz2 &&
tar xf openmpi-1.8.2.tar.bz2 &&
cd openmpi-1.8.2 &&
./configure --prefix=$HOME --enable-mpi-fortran=no &&
make &&
make install
```

PAMHD (and DCCRG) require a few libraries that must be compiled. As the required libraries are the same for both PAMHD and DCCRG follow the instructions on the DCCRG wiki for installing the prerequisites. First download the packages as instructed at <https://gitorious.org/dccrg/pages/Install> then install the libraries into your home directory as instructed at <https://gitorious.org/dccrg/pages/Homedir>. If you're on a supercomputer it might be listed at the bottom of the [Install](https://gitorious.org/dccrg/pages/Install) page.

# Installing PAMHD

Download PAMHD:
```bash
cd $HOME &&
git clone https://github.com/nasailja/pamhd.git
```

and compile it running (GNU) make from the PAMHD root directory:
```bash
cd pamhd &&
make
```

Optionally select another environment to compile for:
```bash
make ENVIRONMENT_MAKEFILE=makefiles/macosx_macports_llvm
```

The `makefiles` directory houses all environment dependent makefiles, if none correspond to your environment request a new one by creating an issue at <https://github.com/nasailja/pamhd/issues/new>