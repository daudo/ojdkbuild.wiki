Goal
----

Install Windows 2012 in VirtualBox.

Outline:

 - [Prerequisites](#prerequisites)
 - [VirtualBox VM Setup](#virtualbox-vm-setup)
 - [Windows Installation](#windows-installation)
 - [Windows Initial Settings](#windows-initial-settings)

Prerequisites
-------------

 - Windows 2012 ISO (see [Win2012ISO](Win2012ISO))
 - host OS with [VirtualBox](https://www.virtualbox.org/wiki/Downloads) installed

VirtualBox VM Setup
-------------------

1) Create new virtual machine in VirtualBox UI with the following settings:

![win2012_07](Win2012VBoxInstall/win2012_07.png)
![win2012_08](Win2012VBoxInstall/win2012_08.png)
![win2012_09](Win2012VBoxInstall/win2012_09.png)
![win2012_10](Win2012VBoxInstall/win2012_10.png)
![win2012_11](Win2012VBoxInstall/win2012_11.png)
![win2012_12](Win2012VBoxInstall/win2012_12.png)

2) In VM settings choose `Storage` and select `9600.17050.WINBLUE_REFRESH.140317-1640_X64FRE_SERVER_EVAL_EN-US-IR3_SSS_X64FREE_EN-US_DV9.ISO` for the CD/DVD drive:

![win2012_13](Win2012VBoxInstall/win2012_13.png)

3) In VM settings choose `Shared Foldes` and select a directory in host OS choosing `Auto-Mount` option. This directory will eventually become available in guest Win2012 as a network directory:

![win2012_14](Win2012VBoxInstall/win2012_14.png)

Windows Installation
--------------------

1) Start virtual machine, select `English` language options in the form that will appear, and click `Install Now`:

![win2012_16](Win2012VBoxInstall/win2012_16.png)

2) Choose `Standard Evaluation (Server with a GUI)`:

![win2012_18](Win2012VBoxInstall/win2012_18.png)

3) Choose `Custom: Install Windows only (advanced)`:

![win2012_20](Win2012VBoxInstall/win2012_20.png)

4) Choose `Disk (0)`, click `Next` and wait for install process to finish:

![win2012_21](Win2012VBoxInstall/win2012_21.png)
![win2012_22](Win2012VBoxInstall/win2012_22.png)
![win2012_24](Win2012VBoxInstall/win2012_24.png)

Windows Initial Settings
------------------------

1) Create a password for `Administrator` user:

![win2012_25](Win2012VBoxInstall/win2012_25.png)

2) Choose `Machine` -> `Insert Ctrl+Alt+Del` in VirtualBox menu:

![win2012_26](Win2012VBoxInstall/win2012_26.png)

3) Enter the `Administrator` password you just created, windows session will be loaded after that:

![win2012_27](Win2012VBoxInstall/win2012_27.png)



