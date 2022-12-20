Welcome to the krn wiki!

**How it works** : 

KRN is a command parser to help you in kernel management from : 
* Packages available from https://kernel.ubuntu.com/~kernel-ppa/mainline/
* Kernel sources available from https://kernel.org/

The main call is based on the _$HOME/bin_ declaration in your PATH : 
* On Ubuntu, it's the default bash skeleton
* On Debian and Redhat, you must add `[ -d $HOME/bin ] && export PATH=$HOME/bin:$PATH` in `$HOME/.profile`

The default CPU architecture is _amd64_, but it can be set to a different value in _GetKernel.sh_ script depending on what you need versus what is available on kernel.ubuntu.com

**Installation instructions** : 
- Download tar.gz file in your home directory
- Extract : `tar cfz krn*.*.tar.gz`
- Use the tool via online help : `krn`

**For cloners** :

You must manually create a symbolic link to use the tool.

The command to be personnalized :
ln -s _ClonedKrnDirectory_/Main.sh _DirectoryInThePath_/krn