Welcome to the krn wiki!

**How it works** : 

KRN is a command parser to help you in kernel management from : 
* Packages available from https://kernel.ubuntu.com/~kernel-ppa/mainline/
* Kernel sources available from https://kernel.org/

The main call is based on the _$HOME/bin_ declaration in your PATH : 
* On Ubuntu, it's the default bash skeleton
* On Debian and Redhat, you must add `[ -d $HOME/bin ] && export PATH=$HOME/bin:$PATH` in `$HOME/.profile`


**Installation instructions** : 
- Download tar.gz file in your home directory
- Extract : `tar cfz krn*.*.tar.gz`
- Configure, it's mandatory : `krn Configure`
- Use the tool via online help : `krn help`

**For cloners** :

You must manually create a symbolic link to use the tool.

The command to be personnalized :
ln -s _ClonedKrnDirectory_/Main.sh _DirectoryInThePath_/krn

**Once installed**

The first step is configuration: `krn configure`
This step installs au prerequisite tools and bash completion. 

If you are trying KRN on a non amd64 architecture, you have to recompile binary tools included : 

```cd $(krn _getvar KRN_EXE)/src```
```make all```