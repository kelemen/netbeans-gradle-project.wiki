[[https://raw.github.com/kelemen/wiki-resources/netbeans-gradle-project/scrshots/project-properties/license.png]]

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
