Registry Keys
-------------

MSI installer sets the following registry keys for `OpenJDK 8`:

`HKLM\Software\JavaSoft\Java Development Kit\<version>`, entries:

 - `JavaHome`: `[INSTALLDIR]`
 - `RuntimeLib`: `[INSTALLDIR]\jre\bin\server\jvm.dll`

`HKLM\Software\JavaSoft\Java Runtime Environment\<version>` , entries:

 - `JavaHome`: `[INSTALLDIR]\jre\`
 - `RuntimeLib`: `[INSTALLDIR]\jre\bin\server\jvm.dll`

Environment Variables
---------------------

Installer appends `[INSTALLDIR]\bin` path to `PATH` environment variable.

Installer does **NOT** set or adjust `JAVA_HOME` environment variable.
