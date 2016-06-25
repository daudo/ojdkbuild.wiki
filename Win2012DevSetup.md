Goal
----

Setup minimal development environment in Windows 2012 that will allow to build `ojdkbuild`.

Outline:

 - [Prerequisites](#prerequisites)
 - [Terminal Emulator](#terminal-emulator)
 - [Git and Unix Tools](#git-and-unix-tools)
 - [Vim Text Editor](#vim-text-editor)
 - [Run the Build](#run-the-build)

Prerequisites
-------------

 - Windows 2012 running in VirtualBox (see [Win2012VBoxInstall](Win2012VBoxInstall))
 - (optional) initial setup for Windows VM (see [Win2012InitialSetup](Win2012InitialSetup))

Terminal Emulator
-----------------

Lets install [ConEmu](https://conemu.github.io/) terminal emulator for `cmd.exe`:

1) Download `ConEmu` installer from [releases page on GitHub](https://github.com/Maximus5/ConEmu/releases) and run it:

![win2012_53](Win2012DevSetup/win2012_53.png)

2) Disable the injection of `ConEmuHk.dll` in initial settings after the installation:

![win2012_57](Win2012DevSetup/win2012_57.png)

Git and Unix Tools
------------------

Lets install [Git for Windows](https://git-for-windows.github.io/) that will provide a `Git Bash` and also the Unix tools that will be available from `cmd.exe`:

1) Download [Git for Windows installer](https://git-scm.com/download/win) and run it:

![win2012_59](Win2012DevSetup/win2012_59.png)

2) Use the following installation options:

![win2012_60](Win2012DevSetup/win2012_60.png)
![win2012_61](Win2012DevSetup/win2012_61.png)
![win2012_62](Win2012DevSetup/win2012_62.png)
![win2012_63](Win2012DevSetup/win2012_63.png)
![win2012_64](Win2012DevSetup/win2012_64.png)

3) Restart `ConEmu` and check that Unix tools are available there:

![win2012_65](Win2012DevSetup/win2012_65.png)

Vim Text Editor
---------------

Lets install [Vim](http://www.vim.org/) text editor and configure it to behave closer to Linux version:

1) Download [Vim installer](http://www.vim.org/download.php) and run it using default installation options:

![win2012_66](Win2012DevSetup/win2012_66.png)

2) Run `vim` with `Administrator` privileges:

![win2012_69](Win2012DevSetup/win2012_69.png)

3) From inside `vim` open a `C:\Program Files (x86)\Vim\_vimrc` configuration file:

![win2012_70](Win2012DevSetup/win2012_70.png)

4) Comment two lines that contain `mswin` options, add your preferred `Vim` settings:

![win2012_72](Win2012DevSetup/win2012_72.png)

5) Check the `Edit with Vim` options work in `Explorer`:

![win2012_79](Win2012DevSetup/win2012_79.png)

Run the Build
-------------

Lets build `ojdkbuild` project:

1) In `ConEmu` run `git clone --recursive https://github.com/ojdkbuild/ojdkbuild.git`:

![win2012_74](Win2012DevSetup/win2012_74.png)

2) Run `cd ojdkbuild` and `run.bat`:

![win2012_76](Win2012DevSetup/win2012_76.png)

3) Wait for build to finish - `OJDKBUILD_FINISH_SUCCESS` should be printed:

![win2012_77](Win2012DevSetup/win2012_77.png)

4) Check resulting binaries in `build` directory:

![win2012_78](Win2012DevSetup/win2012_78.png)