# Introduction

The following is a sequence of `commands` and their explanations of how to install PAMHD. The commands should be copied and pasted into a terminal. It is assumed that each command succeeds, if not you should probably **not** continue with the rest of the commands and instead figure out why the command failed. You can request help by creating a new issue at <https://github.com/nasailja/pamhd/issues/new>.

These instruction require that a 1.8 version of [git](http://git-scm.com) and [mercurial](http://mercurial.selenic.com) are installed. A C++11 compiler is also required such as GCC-4.7 or later. Also make sure that `$HOME/bin` is in your `PATH` environment variable and `$HOME/lib` is in your `LD_LIBRARY_PATH` environment variable (for example in bash do a `echo "export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH" >> $HOME/.bashrc`, similarly for PATH and then log out and log back in).

# Installing prerequisites

As all of the prerequisites are not available in package repositories these instructions install them all into your home directory. This also allows better control of the versions to download/install. If a package is available via the system's package manager you can edit paths to the install location of the package in the makefile (default is makefiles/homedir).

## Header-only prerequisites

```bash
mkdir -p $HOME/libraries &&
cd $HOME/libraries &&
git clone https://github.com/fmihpc/dccrg.git &&
git clone https://github.com/marcel-goldschen-ohm/EigenLab.git &&
hg clone https://bitbucket.org/eigen/eigen &&
git clone https://github.com/nasailja/gensimcell.git &&
git clone https://github.com/louisdx/cxx-prettyprint.git &&
git clone https://github.com/nasailja/phiprof.git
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
### muparserx

```bash
wget "https://doc-0o-58-docs.googleusercontent.com/docs/securesc/ha0ro937gcuc7l7deffksulhg5h7mbp1/qveekumjog9i3maqhnj941iulv00heg3/1416664800000/10606444718388524723/*/0BzuB-ydOOoduNkU4STZxeWJLLTA?e=download" -O muparserx_v3_0_3.zip &&
unzip muparserx_v3_0_3.zip &&
cd muparserx_v3_0_3 &&
make &&
cp bin/libmuparserx.a $HOME/lib/ &&
cp parser/*.h $HOME/include/ &&
cd .. &&
rm -rf muparserx_v3_0_3
```
### cdf

Install CDF library if you want to compile the mhd2cdf program for converting MHD results to CDF format.
```
wget http://cdaweb.gsfc.nasa.gov/pub/software/cdf/dist/cdf35_0_2/linux/cdf35_0-dist-cdf.tar.gz &&
tar xf cdf35_0-dist-cdf.tar.gz &&
cd cdf35_0-dist &&
make OS=linux ENV=gnu all &&
make INSTALLDIR=$HOME install &&
cd .. &&
rm -rf cdf35_0-dist
```

PAMHD (and DCCRG) require a few libraries that must be compiled. As the required libraries are the same for both PAMHD and DCCRG follow the instructions on the DCCRG wiki for installing the prerequisites. First download the packages as instructed at <https://github.com/fmihpc/dccrg/wiki/Install> then install the libraries into your home directory as instructed at <https://github.com/fmihpc/dccrg/wiki/Homedir>. If you're on a supercomputer instructions for it might be listed at the bottom of the [Install](https://gitorious.org/dccrg/pages/Install) page.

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