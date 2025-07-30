# Installation

Ravioli Views is a shadeable library hosted on Maven Central. You must shade it into your plugin's final JAR and relocate its packages to prevent conflicts with other plugins.

**Latest Version:** `1.0.13`
*(You can find all available versions on [Maven Central](https://search.maven.org/artifact/dev.mckelle/ravioli-views-paper))*

---

### Gradle (Kotlin DSL) - Recommended

This is the standard way to shade the library into your Paper plugin.

#### 1. Add Plugins

Make sure you have the `shadow` plugin applied in your `build.gradle.kts`.

```kotlin
// build.gradle.kts

plugins {
    id("com.gradleup.shadow") version "9.0.0-rc2"
    // Your other plugins...
}
```

#### 2. Add the Repository & Dependency

Add `mavenCentral()` to your repositories and `ravioli-views-paper` as an `implementation` dependency.

```kotlin
// build.gradle.kts

repositories {
    mavenCentral()
}

dependencies {
    implementation("dev.mckelle:ravioli-views-paper:1.0.13")
}
```

#### 3. Configure Shading and Relocation

Add a `shadowJar` task to relocate the library's packages. **This is a critical step.** Relocating prevents your plugin from conflicting with other plugins that might also use Ravioli Views.

```kotlin
// build.gradle.kts

tasks {
    shadowJar {
        relocate("dev.mckelle.gui", "com.yourplugin.libs.gui") // IMPORTANT: Change this to your own package
    }
}
```

---

### Maven

If you are using Maven, you need to configure the `maven-shade-plugin`.

#### 1. Add the Dependency

Add the `ravioli-views-paper` dependency to your `pom.xml`.

```xml
<!-- pom.xml -->

<dependencies>
    <dependency>
        <groupId>dev.mckelle</groupId>
        <artifactId>ravioli-views-paper</artifactId>
        <version>1.0.13</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

#### 2. Configure the Shade Plugin

Add the `maven-shade-plugin` to your `build` section and configure the relocation rule. **This is a critical step.**

```xml
<!-- pom.xml -->

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.5.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <relocations>
                    <relocation>
                        <pattern>dev.mckelle.gui</pattern>
                        <!-- IMPORTANT: Change this to your own package -->
                        <shadedPattern>com.yourplugin.libs.gui</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Next Steps

Now that you have the library installed and configured for shading, head over to the **[Your First View](https://github.com/Kazzababe/ravioli-views/wiki/Your-First-View)** tutorial to create your first GUI!