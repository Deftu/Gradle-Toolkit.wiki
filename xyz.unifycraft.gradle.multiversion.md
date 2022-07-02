Sets up ReplayMod preprocessor and Architectury Loom
plugins to support multi-versioning. This
is best used along with `xyz.unifycraft.gradle.tools` or
`xyz.unifycraft.gradle.tools.loom`.

To set up preprocessor, you're going to need to make
multiple Gradle subprojects for each Minecraft version
and platform that you want to support. To do this, it is
recommended to use the Gradle Kotlin DSL for a more reliable
setup. Set this up in your Gradle settings file:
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
Once the above is in your `settings.gradle.kts` file, rename
what would be (or set up) your `build.gradle.kts` as `version.gradle.kts`.
We do this because it's easier to understand what build file is used for
your source. Your new `build.gradle`(`.kts`) file will now serve as a
preprocessor config file.