Generally, I like to setup Eclipse from bare-bones, to avoid unnecessary plug-ins cluttering the UI and startup.

# General Installation

Download the [Runtime Binary](http://download.eclipse.org/eclipse/downloads/#PlatformRuntime) - Oxygen is currently 4.7.2. Choose the entry for the OS under the "Platform Runtime Binary" Heading. This installs Eclipse without any plug-ins by default, allowing greater customization
After downloading, install the following via the update site installation method (Help -> Install New Software). The below is of the format (Update Site -> Group -> Feature)
- Oxygen
  - Collaboration
    - Eclipse Git Team Provider
  - General Purpose Tools
    - Marketplace Client
  - Programming Languages
    - Eclipse Java Development Tools
    - JavaScript Development Tools
  - Web, XML, Java EE and OSGi Enterprise Development
    - Eclipse Faceted * (All features which start with Eclipse Faceted)
    - Eclipse Java Web Developer Tools
    - Eclipse Web Developer Tools
    - JST Server Adapters
    - JST Server Adapters Extensions

Finally, install the "Buildship Gradle Integration" Plug-in and "Test NG" plug-in via Eclipse Marketplace

# Configuration Customization

Edit eclipse.ini to:

```
-startup
plugins/org.eclipse.equinox.launcher_1.3.201.v20161025-1711.jar
--launcher.library
plugins/org.eclipse.equinox.launcher.gtk.linux.x86_64_1.1.401.v20161122-1740
-showsplash
org.eclipse.platform
--launcher.defaultAction
openFile
--launcher.appendVmargs
--launcher.GTK_version
2
-vmargs
-Dosgi.requiredJavaVersion=1.8
-Duser.name=(username)
-Xms256m
-Xmx2048m
-Dorg.eclipse.swt.browser.DefaultType=webkit
-Dorg.eclipse.swt.browser.UseWebKitGTK=true
```

These edits do the following:

- `--launcher.GTK_version 2`
  - Fixes issues with some linux versiosn where it freezes creating projects and new classes. The newline between the switch and the 2 is intentional
- `-Duser.name`
  - Sets the value of the `user` variable in Eclipse templates
- `-Xms256m`
  - Increases the minimum amount of memory allocated for the Java process running Eclipse to 256 MB
- `-Xmx2048m`
  - Increases the maximum allowed memory for the Java process running Eclipse to 2 GB
- `-Dorg.eclipse.swt.browser.DefaultType=webkit` && `-Dorg.eclipse.swt.browser.UseWebKitGTK=true`
  - The two above together prevent errors when using the Markdown plug-in to preview *.md files

Finally, setup JDK bindings
