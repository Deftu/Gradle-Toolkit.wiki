# About
Automatically sets up Architectury
Loom and provides helpful utilities to
better manage your project.

This plugin will automatically configure
the `minecraft`, `mappings`, `forge` and
Fabric loader configurations depending on
data you provide in your properties file
under the minecraft namespace.

# Setup
To set up the `MCData` variables, set the
following properties in your `gradle.properties`:
```properties
minecraft.version=1.12.2
loom.platform=forge
```
The `loom.platform` determines whether or not
Architectury Loom will be using Forge or Fabric
for your project.
