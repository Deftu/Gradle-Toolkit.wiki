Sets up ReplayMod preprocessor and Architectury Loom
plugins to support multi-versioning. This
is best used along with `xyz.unifycraft.gradle.tools` or
`xyz.unifycraft.gradle.tools.loom`.

To set up preprocessor, you're going to need to make
multiple Gradle subprojects for each Minecraft version
and platform that you want to support. To do this, set
this up in your Gradle settings file:
```kts
listOf(
    "1.8.9-forge",
    "1.12.2-forge"
).forEach { version ->
    include(":$version")
    project(":$version").apply {
        projectDir = file("versions/$version")
        buildFileName = "../../version.gradle.kts"
    }
}
```