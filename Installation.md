# Installation

## Requirements

- **Java 17** or higher
- **Paper 1.20.x** or **Paper 1.21+**

## Adding the Dependency

You only need the platform-specific dependency — it transitively includes the `api` and `core` modules.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    implementation("dev.mckelle:ravioli-views-paper:1.1.27")
}
```

### Gradle (Groovy DSL)

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'dev.mckelle:ravioli-views-paper:1.1.27'
}
```

### Maven

```xml
<dependency>
    <groupId>dev.mckelle</groupId>
    <artifactId>ravioli-views-paper</artifactId>
    <version>1.1.27</version>
</dependency>
```

> **Tip:** Check the [Maven Central badge](https://central.sonatype.com/artifact/dev.mckelle/ravioli-views-paper) for the latest version number.

## Shading & Relocation

Ravioli Views is a library, not a standalone plugin. You must **shade** it into your plugin jar. We recommend the [Shadow plugin](https://github.com/GradleUp/shadow) with relocation to avoid classpath conflicts:

```kotlin
plugins {
    id("com.gradleup.shadow") version "8.3.6"
}

tasks.shadowJar {
    relocate("dev.mckelle.gui", "your.plugin.package.libs.gui")
}
```

## Setting Up ViewManager

`ViewManager` is the central entry point. Create one instance in your plugin's `onEnable()`, register your views, then call `register()` to wire up the Bukkit event listeners.

```java
import dev.mckelle.gui.paper.ViewManager;

public final class MyPlugin extends JavaPlugin {
    private ViewManager viewManager;

    @Override
    public void onEnable() {
        this.viewManager = new ViewManager(this);

        // Register your views
        this.viewManager.registerView(new MyView());
        this.viewManager.registerView(new ShopView());

        // Register Bukkit event listeners (required)
        this.viewManager.register();
    }
}
```

## Opening Views

Once registered, open a view for a player from anywhere in your plugin:

```java
// View without props
viewManager.openView(MyView.class, player);

// View with props
viewManager.openView(ShopView.class, player, new ShopProps("weapons"));
```

`openView()` is thread-safe — if called from an async thread, it automatically schedules the open on the main thread.

## Modules Overview

| Module | Artifact | Description |
|---|---|---|
| **API** | `dev.mckelle:ravioli-views-api` | Public interfaces, state types, annotations. Stable contract. |
| **Core** | `dev.mckelle:ravioli-views-core` | Diff engine, reconciler, hooks, render context. Platform-agnostic. |
| **Paper** | `dev.mckelle:ravioli-views-paper` | Paper-specific views, components, event handling, scheduling. |

You typically only depend on `ravioli-views-paper` — it pulls in the other modules automatically.
