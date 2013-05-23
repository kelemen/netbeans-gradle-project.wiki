General Description
-------------------

You can find the properties of the project by bringing up the context menu of the project node (e.g.: right clicking on the project node) and selecting "Project Properties". These properties will affect every project in the same multi-project build of the project whose project properties were requested. As of plugin version 1.2.1 there are more panels you can set properties on. Only the "Gradle project" node allows to use different profiles, other panels will save their settings in ".nb-gradle-properties" (i.e., in the default profile).

### Profiles ###

There can be multiple profiles/configurations set for a Gradle project. Amongst the profiles there is always a default one ("&lt;Default Profile&gt;") and others can be freely added. Notice in the the "Inherit" checkbox next to each property in the project properties dialog. When you are editting a profile different to the default one and leave the "Inherit" box checked, it will inherit the value from the same property of the default profile (which might also inherit the "factory default"). The default profile property inheritance rule is different from property to property I will describe it in the decription of the property.

### Storage of profiles ###

The properties of the default profile are stored in the ".nb-gradle-properties" file located in the directory where the "settings.gradle" is located (if there is none, then in the directory of the project).

The properties of additional profiles are stored in the ".nb-gradle/profiles" directory within the directory containing ".nb-gradle-properties". Each .profile file here is a profile where the name of the file is the name of the profile (note that this implies, that you can only give a name for the profile which is also a valid filename).

Gradle project
--------------

[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/project-properties.png]]

### Description of properties ###

- **Source file encoding**: As the name suggests, source files will be assumed to have this character encoding. The string is passed to Charset.forName, so you should specify one that is valid for this method. The factory default is "UTF-8".
- **Gradle home**: The Gradle distribution used to execute Gradle tasks. There are four ways you can specify the distribution to use:
  1. You can tell Gradle to use the version defined for the Gradle Wrapper by leaving the edit box empty. There is a bug in version 1.1.9 which prevents the plugin from saving this property when doing so. This bug is fixed in 1.2.0.
  2. You can specify the version of Gradle to use by writing "?VER=&lt;version-of-gradle&gt;". For example: "?VER=1.3".
  3. You can specify the URL of the zip file containing the Gradle distribution by writing "?DIST=&lt;url&gt;". For example: "?DIST=http://services.gradle.org/distributions/gradle-1.3-bin.zip".
  4. You can specify the location of the local directory containing the Gradle distribution. This is not recommended because you will need to specify an absolute path here and it might not be a good practice to specify absolute path in project properties. (you may prefix this with "?INST=" but it is not needed)
  
  The factory default for this property is the Gradle distribution specified in the global settings.
- **Platform for build scripts**: The JDK on the classpath of the build scripts when executing tasks or loading the project. The factory default for this property is the JDK specified for the scripts in the global settings.
- **Target platform**: The JDK specified for the classpath of the projects. As of 1.2.0, this property is only for edittin the sources, running Gradle tasks will ignore the value of this property. This might change in the future however. If you allowed so in the global settings, then default value is the one specified by the build script (for this to surely work, you have to use the `idea` plugin). If you didn't allow to rely on the platform defined by the build script, then the default is the JDK used to load NetBeans.
- **Source level**: The source compatibility level for Java source files. This is used only by the editor to allow or disallow language constructs (such as switch over strings). Although you can choose "1.8" here, to the best of my knowledge the first version of NetBeans supporting Java 8 is NetBeans 7.4. Note that I have not checked this plugin if it works with NetBeans 7.4. If you allowed so in the global settings, then default value is the one specified by the build script (for this to surely work, you have to use the `idea` plugin). If you didn't allow to rely on the source level specified in the build script, then the default value for this property is the version of the specified target platform.

### Manage Tasks ###

By clicking "Manage Tasks", you can specify predefined Gradle tasks which you often execute. This is described in detail in the [[description of custom tasks|Custom Tasks]].

### Manage Built-In Tasks ###

By clicking "Manage Built-In Tasks", you can adjust the tasks of every built-in commands (such as build, run, etc.). This is described in detail in the [[description of build commands|Build Commands]].


License Header
--------------

[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/project-properties-license.png]]

Settings on this panel will only affect template files of NetBeans. That is, these settings can be configured, so that NetBeans automatically prepends the license to newly created files.

### Description of properties ###

- **Organization**: Most predefined templates can replace the `organization` variable with a string in the license template. Settings this property allows for such templates to automatically replace the organization name in the license header. Setting this property is optional.
- **License name**: This is intended to be a short name of your license. If you don't define the license template file yourself, then a license based on this value will be looked up from the predefined license templates of NetBeans. As of NetBeans 7.3, the following licenses are available with the full NetBeans installation (some might only be available if you activate certain plugins):
  - *apache20*: Apache License 2.0
  - *bsd*: BSD 2-Clause License
  - *cddl-netbeans-sun*: NetBeans CDDL/GPL
  - *epl10*: Eclipse Public License 1.0
  - *gpl20*: General Public License 2.0
  - *gpl30*: General Public License 3.0
  - *lgpl21*: Lesser GPL 2.1
  - *mit*: MIT License

  This property is mandatory if you want to add license header to your files, if you don't set this property, then license header will not be added automatically (except for the default license).
- **License template**: This is the path to your license template file to be added to files. If you define a relative path here (which is recommended), it is considered to be relative to the directory of the root project. Note that NetBeans expects this file to be in a certain format, for reference see predefined license templates in "Tools/Templates/Licenses". This property is optional, if you don't set this property then the license will be looked up from the predefined template list of NetBeans.


Formatting
----------

This panel contains the usual formatting rules for this project. You may set this if you don't want to rely on global defaults.


Line Endings
------------

This panel contains the properties for the [Change Line Endings on Save plugin](http://plugins.netbeans.org/plugin/46829/change-line-endings-on-save) if you have it installed.
