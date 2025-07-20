# API Usage

## Installation

Since 0.5.0, Northstar Redux is available as a maven dependency on https://repo.mc-skyplex.net.
Jars are built automatically with each commit and include mod, sources and Javadoc jars.

Releases use the first 10 character from the commit hash followed by the Minecraft version and optionally specifier, eg: `x.y.z-a1b2c3d4e5+1.20.1-create5`
Specific versions are included at the bottom of the [changelog](https://modrinth.com/mod/northstar-redux/changelog).

JavaDoc is available [here](https://repo.mc-skyplex.net/javadoc/releases/com/lightning/northstar/Northstar/latest)

<details>
<summary>Gradle</summary>

```groovy
repositories {
    maven {
        name = 'SkyPlexMC'
        url = 'https://repo.mc-skyplex.net/releases/'
    }
}
```
```groovy
dependencies {
	implementation fg.deobf("com.lightning.northstar:Northstar:version") // ForgeGradle
    modImplementation "com.lightning.northstar:Northstar:version" // Loom or ModDevGradle legacy
    implementation "com.lightning.northstar:Northstar:version" // ModDevGradle
}
```
</details>
<details>
<summary>The cooler Gradle (Kotlin)</summary>

```groovy
repositories {
    maven("https://repo.mc-skyplex.net/releases/") { name = "SkyPlexMC" }
}
```
```groovy
dependencies {
	implementation(fg.deobf("com.lightning.northstar:Northstar:version")) // ForgeGradle
    modImplementation("com.lightning.northstar:Northstar:version") // Loom or ModDevGradle Legacy
    implementation("com.lightning.northstar:Northstar:version") // ModDevGradle
}
```
</details>

## Documentation

There isn't much documentation yet.
Javadoc is slowly being added as new stuff is added/reworked, looking at how code is used should be the best way to learn and be fairly easy as IDEs combined with sources make browsing it easier than ever.
If you still have questions on how X works or how to do Y, you can always ask on our [Discord](https://discord.gg/nn96VTzeqj).
