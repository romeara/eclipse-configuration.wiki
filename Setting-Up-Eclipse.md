Generally, I like to setup Eclipse from bare-bones, to avoid unnecessary plug-ins cluttering the UI and startup.

# General Installation

Download the [latest version](http://download.eclipse.org/eclipse/downloads/#PlatformRuntime) under "Downloads" (Click version -> Runtime Binaries -> Select OS). This installs Eclipse without any plug-ins by default, allowing greater customization
After downloading, install the following via the update site installation method (Help -> Install New Software). The below is of the format (Update Site -> Group -> Feature)
- (Eclipse Release Name, ex: 2024-12)
  - Collaboration
    - Git Integration for Eclipse
    - Git Integration for Eclipse - GitFlow Support
  - General Purpose Tools
    - Buildship: Eclipse Plug-ins for Gradle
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

Finally, install the "Test NG" plug-in via Eclipse Marketplace

# Configuration Customization

Edit eclipse.ini to include the following under the `--vmargs` section:

```
-Duser.name=(username)
-Xms256m
-Xmx2048m
```

These edits do the following:

- `-Duser.name`
  - Sets the value of the `user` variable in Eclipse templates
- `-Xms256m`
  - Increases the minimum amount of memory allocated for the Java process running Eclipse to 256 MB
- `-Xmx2048m`
  - Increases the maximum allowed memory for the Java process running Eclipse to 2 GB

# Final Steps

Finally, setup JDK bindings

# (Optional)

I personally wanted better template functionality, so I helped create a [plug-in](https://github.com/StarChart-Labs/eclipse-dynamic-templates) for it, which I add to new installations
