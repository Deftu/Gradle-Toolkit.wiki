# About
This plugin applies various utilities to your
Gradle project. This applies all plugins bundled
inside the toolkit that include utilities which
may fit your needs, aside from the multi-version
utilities. These plugins will be automatically
configured to suit your needs by default. 

# Usage
This plugin will do everything for you automatically.
You need to be using Java 17 and *at least* Gradle 7
for this plugin to work, as such it will throw an error
if both of those requirements are not met.

GitHub data will automatically be collected and added
to your project as a Gradle extension. This data can
be used with `githubData`. You can read more about this
[here](../GitHub-Data).

The `xyz.unifycraft.gradle.tools.configure` and
`xyz.unifycraft.gradle.tools.repo` plugins will automatically
be applied, and have their own optional functionality which can
be configured via your `gradle.properties`. You can read more about
them on their respective wiki pages.
