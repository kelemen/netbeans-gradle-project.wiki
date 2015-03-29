[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/global-settings/gradle-installation.png]]

### Gradle Installation Directory ###

This is the directory where your Gradle installation is located. If not specified otherwise in the properties of the project, this Gradle installation will be used to load Gradle projects and execute tasks. An additional benefit to set this directory is that if it also contains the sources of Gradle, <kbd>CTRL</kbd> clicking on a class of Gradle in a .gradle file will bring you to the sources of the class. Also the editor in NetBeans will see as if this Gradle installation is on the class path of the opened .gradle files. If you leave this field blank, then Gradle will try to deduce the version required to load a project from the Gradle wrapper deployed to the project or if there is no wrapper it will fall-back to the version of the Tooling API embeded with the plugin (currently, 1.0).

As of plugin version 1.1.9, you have additional options here. You might write "?VER=&lt;version-number&gt;" (e.g.: "?VER=1.3" to have Gradle automatically download the specified version of Gradle and use it for the builds. Or you may even write "?DIST=&lt;url&gt;" where you may replace "&lt;url&gt;" with an url to a zip file containing the Gradle distribution. For the reference, you can use "?INST=&lt;path&gt;" which is equivalent to omitting "?INST=".

Regardless of the additional options, I recommend to set a local directory of a Gradle installation here, since if you don't, you will lose some editor features of .gradle files. You can always override this in the project properties if you would like so.

### Gradle user home directory ###

This specifies directory where Gradle stores its caches and additional files needed for it to work. Usually you should leave this field blank to use the default but if you do not have enough disk space in the default location, you might adjust it to whatever you like (a bug in Gradle prevents this feature from actually being used for useful purposes).
