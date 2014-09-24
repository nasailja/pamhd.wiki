# Introduction

The following is a sequence of `commands` and their explanations of how to install PAMHD. The commands should be copied and pasted into a terminal. It is assumed that each command succeeds, if not you should probably **not** continue with the rest of the commands and instead figure out why the command failed. You can request help by creating a new issue at <https://github.com/nasailja/pamhd/issues/new>.

These instruction require that [git](http://git-scm.com) and [mercurial](http://mercurial.selenic.com) are installed. A C++11 compiler is also required such as GCC-4.7 or later.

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

## Prerequisites requiring compilation (work in progress)

PAMHD (and DCCRG) require a few libraries that must be compiled. As the required libraries are the same for both PAMHD and DCCRG follow the instructions on the DCCRG wiki for installing the prerequisites. First download the packages as instructed at <https://gitorious.org/dccrg/pages/Install> then install the libraries into your home directory as instructed at <https://gitorious.org/dccrg/pages/Homedir> but use `$HOME/libraries` instead of `$HOME` as the prefix. If you're on a supercomputer it might be listed at the bottom of the Install page.


# Compiling PAMHD

Download PAMHD:
```bash
cd $HOME &&
git clone https://github.com/nasailja/pamhd.git
```

and compile PAMHD by running (GNU) make from the PAMHD root directory:
```bash
cd pamhd &&
make
```

Optionally select another environment to compile for:
```bash
make ENVIRONMENT_MAKEFILE=makefiles/macosx_macports_llvm
```

The `makefiles` directory houses all environment dependent makefiles, if none correspond to your environment request a new one by creating an issue at <https://github.com/nasailja/pamhd/issues/new>