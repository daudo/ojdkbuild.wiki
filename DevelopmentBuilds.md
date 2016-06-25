Goal
----

Build `ojdkbuild` allowing to choose different `make` targets and allowing to run fast partial builds repeatedly after adding changes to OpenJDK source code.

Outline:

 - [Prerequisites](#prerequisites)
 - [Process](#process)
 - [OpenJDK Build Targets](#openjdk-build-targets)

Prerequisites
-------------

 - development setup on Windows 2012 that allows to run one-off builds using `run.bat` launcher (see [Win2012DevSetup](Win2012DevSetup))

Process
-------

1) In terminal emulator in `ojdkbuild` root directory run the following script to setup the development environment:

    devshell.bat
    
2) Go to the `build` directory and cleanup possible existing build artifacts. Note that build artifacts of OpenJDK itself won't be cleaned up by this command - they be deleted later during `openjdk` nmake target.

    cd build
    creset

3) Configure overall CMake project (that contains OpenJDK and dependencies) specifying `DEV_MODE` option:

     cmake ../src/java-1.8.0-openjdk -Dopenjdk_DEV_MODE=ON

4) Run default `nmake` target to build all the dependencies (FreeType, NSS etc):

     nmake

5) Run `openjdk` target. In development mode this target will clean old build artifacts and will run `configure` for OpenJDK, but won't run `make`:

    nmake openjdk

6) Now `bash` command line with configured OpenJDK build environment is provided to the user:

    uname -a
    > CYGWIN_NT-6.2-WOW64 WIN-QBOE15UKBPJ 1.7.17(0.262/5/3) 2012-10-19 14:39 i686 Cygwin

OpenJDK Build Targets
---------------------

Following OpenJDK `make` targets can be run repeatably in configured shell:

 - `make`: default target that will build `exploded-image` in `ojdkbuild/java-1.8.0-openjdk/build/windows-x86_64-normal-server-(release|debug)/jdk` directory
 - `make clean`: cleans all OpenJDK build artifacts; OpenJDK build dependencies that were built by the `nmake` will be left intact
 - `make images`: build OpenJDK and bundle `jdk` image in `ojdkbuild/java-1.8.0-openjdk/build/windows-x86_64-normal-server-(release|debug)/images/j2sdk-image` directory
 - `make all`: build jdk image and additionally generate apidocs for  it

