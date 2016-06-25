Goal
----

Configure basic Windows settings to make it more convenient to use inside a VM.

Outline:

 - [Prerequisites](#prerequisites)
 - [Evaluation License](#evaluation-license)
 - [Guest Additions](#guest-additions)
 - [Server Manager](#server-manager)
 - [Automatic Login](#automatic-login)
 - [Folder Options](#folder-options)
 - [Windows Update](#windows-update)

Prerequisites
-------------

 - Windows 2012 installed in VirtualBox (see [Win2012VBoxInstall](Win2012VBoxInstall))

Evaluation License
------------------

Lets obtain a free 180 days evaluation license from Microsoft:

1) Run `cmd.exe` command line:

![win2012_29](Win2012InitialSetup/win2012_29.png)

2) Type `slmgr /ato`, in some seconds system will be registered with Microsoft and activation confirmation window should appear:

![win2012_31](Win2012InitialSetup/win2012_31.png)

3) Type `slmgr /dlv` to check the license details:

![win2012_32](Win2012InitialSetup/win2012_32.png)

Guest Additions
---------------

Lets install VirtualBox guest additions to enable a shared folder support, window resizing and shared clipboard:

1) In VirtualBox menu choose `Devices` -> `Insert Guest Additions CD Image`. Run `VBoxWindowsAdditions-amd64.exe` from the mounted CD drive:

![win2012_33](Win2012InitialSetup/win2012_33.png)
![win2012_34](Win2012InitialSetup/win2012_34.png)

2) Choose default options in installer UI:

![win2012_36](Win2012InitialSetup/win2012_36.png)
![win2012_38](Win2012InitialSetup/win2012_38.png)

3) Check that shared folder is mounted automatically after the reboot:

![win2012_47](Win2012InitialSetup/win2012_47.png)

Server Manager
--------------

Lets disable `Server Manager` application on OS startup:

1) In `Server Manager` menu choose `Manage` -> `Server Manager Properties` and disable autostart there:

![win2012_28](Win2012InitialSetup/win2012_28.png)

Automatic Login
---------------

Lets make the VM to login as `Administrator` automatically after the boot:

1) Open `Local Security Policy` UI:

![win2012_40](Win2012InitialSetup/win2012_40.png)

2) Disable `Ctrl+Alt+Del` requirement:

![win2012_41](Win2012InitialSetup/win2012_41.png)

3) Disable (prolong) password expiry:

![win2012_42](Win2012InitialSetup/win2012_42.png)

4) Open `netplwiz` utility:

![win2012_43](Win2012InitialSetup/win2012_43.png)

5) Enable login without password:

![win2012_44](Win2012InitialSetup/win2012_44.png)

Folder Options
--------------

Lets allow showing file extensions and hidden files in `Explorer`:

1) In `Explorer` choose `View` -> `Options` -> `Change folder and search options` -> `View`. Choose the required options there:

![win2012_49](Win2012InitialSetup/win2012_49.png)

Windows Update
--------------

1) To install OS updates open "Windows Updates". First time update installation can take a long time (hour+):

![win2012_45](Win2012InitialSetup/win2012_45.png)
![win2012_46](Win2012InitialSetup/win2012_46.png)

