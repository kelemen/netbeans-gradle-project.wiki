[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/global-settings/tasks.png]]

### Skip tests for common tasks not directly related to testing ###

As with the Maven plugin, if you don't want to run unit tests just because executing the build command, you should check this. Technically, this will add "-x test" as an argument to appropriate commands.

### Skip check for common tasks not directly related to check ###

If you don't want to run the check task just because executing the build command, you should check this. Technically, this will add "-x check" as an argument to appropriate commands.

### Always clear the output window ###

If this is not checked, the plugin will append to the output window of non-blocking tasks (non-blocking tasks are tasks marked so, that is, you wish to wait for them to terminate before starting other tasks). If checked, the output window will be cleared after starting a new Gradle task. Choose your preference.

### Don't add tasks to build script automatically ###

The plugin will add an init script to execute before your tasks. This should not interfere with your build as it only adds "run" and "debug" tasks if you did not add them manually. Regardless, it is technically possible to write a build script which fails with the init script added, so you have the option to disable automatically adding this init script.

### Replace LF on the standard input with platform specific line separator ###

When you type something in the output window, Unix line separators ('\n' characters) will be replaced with the platform specific line separator. The reason to have this enabled is that Gradle won't forward the input to the build script's standard input until it receives the platform specific line separator.
