GCC is used to compile C code, some linux distributions come by default with GCC installed

First check if you already have it installed

> gcc --version

If this don't output the version, you'll need to install GCC

On debian based systems (ubuntu based aswell):

> sudo apt install build-essential

On Fedora based systems:

> sudo yum install gcc

On arch based systems:

> pacman -S gcc

Now you can check again the application using `gcc --version`, and see the [Usage](https://github.com/marcospb19
/loadingNewYear#Usage) section.