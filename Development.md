In case you want to build the source code, you will need latest version of NetBeans. Opening the project is done the usual way (File/Open Project). As you can see there two projects in the repository and one of them is a gradle project ("netbeans-gradle-default-models"). In order to build the plugin itself, first you must install "netbeans-gradle-default-models" into the local Maven repositry. You have the following options to do this:

- From the "netbeans-gradle-default-models" directory. Run `gradlew install`.
- You can also open "netbeans-gradle-default-models" in NetBeans where you may:
  - Build the project (this will also run tests).
  - From the project's context menu: "Tasks/install" (this won't run tests).

Once you have installed "netbeans-gradle-default-models", you will be able to build "netbeans-gradle-plugin".

- **Run**: Starts a new instance of NetBeans which will have an initially empty user directory in *build/testuserdir* and therefore changes made to this newly started NetBeans won't affect your installed version of NetBeans. The started NetBeans will have this plugin installed but nothing else, so if you need something, you will have to install it. If you don't clean the project (remove the *userdir* directory), your settings will be remebered if you "run" the plugin again.
- **Debug**: The same as with *run* but debuggin enabled. You can set breakpoints and do anything like with other projects.
- **Build**: Builds this plugin and creates the *nbm* file which you may use to install the plugin manually. Though, if you build the plugin it won't be signed but it doesn't really matter if you install it for yourself.

**Important note**: The *run* and *debug* commands do not automatically build this project. Therefore, you will have to build the project before running or debugging.