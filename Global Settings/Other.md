[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/global-settings/other.png]]

### Number of projects to cache ###

As the name suggests, this is how many already loaded projects is the plugin allowed to cache in memory. You should really set this to at least the number of projects found in all the opened multi-project builds, otherwise you might experience unwanted project reloads in the background.

### Compile on save ###

If you select this option, every time you save a file, the project owning that file is recompiled in the background. The recompiling is done by executing the task asssociated with the "Apply Code Changes" command (which is "classes" by default). Also, if you have a debugging session open, an attempt will be made to reload the classes in the debugee.
