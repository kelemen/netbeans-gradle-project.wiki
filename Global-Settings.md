The global settings for the plugin can be found in "Tools/Options/Miscellaneous/Gradle". Although in most cases things should work without touching these settings, you should take your time to adjust these settings to your liking.

[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/global-settings.png]]

### Gradle Installation Directory ###

This is the directory where your Gradle installation is located. If not specified otherwise in the properties of the project, this Gradle installation will be used to load Gradle projects and execute tasks. An additional benefit to set this directory is that if it also contains the sources of Gradle, ctrl clicking on a class of Gradle in a .gradle file will bring you to the sources of the class. Also the editor in NetBeans will see as if this Gradle installation is on the class path of the opened .gradle files. If you leave this field blank, then Gradle will try to deduce the version required to load a project from the Gradle wrapper deployed to the project or if there is no wrapper it will fall-back to the version of the Tooling API embeded with the plugin (currently, 1.0).

As of plugin version 1.1.9, you have additional options here. You might write "?VER=&lt;version-number&gt;" (e.g.: "?VER=1.3" to have Gradle automatically download the specified version of Gradle and use it for the builds. Or you may even write "?DIST=&lt;url&gt;" where you may replace "&lt;url&gt;" with an url to a zip file containing the Gradle distribution. For the reference, you can use "?INST=&lt;path&gt;" which is equivalent to omitting "?INST=".

Regardless of the additional options, I recommend to set a local directory of a Gradle installation here, since if you don't you will lose some editor features of .gradle files. You can always override this in the project properties if you would like so.

### Gradle user home directory ###

This specifies directory where Gradle stores its caches and additional files needed for it to work. Usually you should leave this field blank to use the default but if you do not have enough disk space in the default location, you might adjust it to whatever you like (a bug in Gradle prevents this feature from actually being used for useful purposes).

### JDK used to load Gradle projects ###

As the title suggests, this is the JDK which is used for Gradle projects by default. Also the editor will assume that this JDK is on the classpath of the .gradle files. You should probably set this one to the highest version of JDK available to you.

### Build script evaluation strategy ###

In case you are using Gradle 1.9 or above, the plugin now can do a better analysis of your build script. This new build script evaluation strategy is enabled by selecting the "Newest possible" strategy. However, this strategy no longer relies on the "idea" plugin of Gradle. If the old evaluation strategy worked for you but this new strategy does not, you can switch back to the old method by selecting "Idea plugin based".

**Important note**: When you are using the new strategy, the sources are no longer downloaded automatically. Instead, you have to manually request so in the context menu of the "Dependencies" node.

Allows using the new API introduced in Gradle 1.8 (note that Gradle 1.8 is itself broken, no matter what API is being used). You should have this checkbox checked unless it breaks something for you as it understands your project better. Note that when using the new API, sources are not downloaded automatically but can be downloaded by right clicking the dependencies node in the project view.

### Gradle JVM arguments ###

You might add JVM arguments applied to each and every Gradle task execution (even loading projects). The intended purpose is to specify memory constraints for the JVM (e.g.: "-Xmx512m").

### Skip tests for common tasks not directly related to testing ###

As with the Maven plugin, if you don't want to run unit tests just because executing the build command, you should check this. Technically, this will add "-x test" as an argument to appropriate commands.

### Number of projects to cache ###

As the name suggests, this is how many already loaded projects is the plugin allowed to cache in memory. You should really set this to at least the number of projects found in all the openend multi-project builds otherwise you might experience unwanted project reloads in the background.

### Always clear the output window ###

If this is not checked, the plugin will append to the output window of non-blocking tasks (non-blocking tasks are tasks marked so, that is, you whish to wait for them to terminate before starting another tasks). If checked, the output window will be cleared after starting a new Gradle task. Choose your preference.

### Don't add tasks to build script automatically ###

The plugin will add an init script to execute before your tasks. This should not interfere with your build as it only adds "run" and "debug" tasks if you did not add them manually. Regardless, it is technically possible to write a build script which fails with the init script added, so you have the option to disable automatically adding this init script.

### May rely on source level / target compatibility defined by the build script ###

You may allow the plugin to try to deduce the required Java version from the build scripts. That is, from the `sourceCompatibility` and the `targetCompatibility` properties. Note however, that for this to work properly, you have to apply the `idea` plugin (yes, not a typo, you need the idea plugin) on the root project. Also, you have to also apply the `java` plugin before applying the `idea` plugin on the root project. If you don't want to apply the `java` plugin, then you have to manually adjust the `idea.project.jdkName` and the `idea.project.languageLevel` properties in the root project.

This option is ignored when using the new API introduced in Gradle 1.8 as the new API is reliable without extra configuration.
