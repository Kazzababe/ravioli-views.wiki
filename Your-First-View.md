# Your First View

This guide will walk you through creating your first simple GUI with Ravioli Views. We'll create a static 3-row inventory with a single item in the center. By the end, you'll understand the basic lifecycle of a `View`.

### Prerequisites

Before you start, make sure you have followed the steps on the **[Installation](https://github.com/Kazzababe/ravioli-views/wiki/Installation)** page and have the library shaded into your plugin.

---

### Step 1: Setting up the `ViewManager`

The `ViewManager` is the heart of the library. It handles registering views, managing player sessions, and listening for inventory events. You should create one instance of it for your plugin and call the `ViewManager#register` method in `onEnable` to initialize it.

```java
// In your main plugin class, e.g., YourPlugin.java

import dev.mckelle.gui.paper.ViewManager;
import org.bukkit.plugin.java.JavaPlugin;
import org.jetbrains.annotations.NotNull;

public final class YourPlugin extends JavaPlugin {
    private final ViewManager viewManager = new ViewManager(this);

    @Override
    public void onEnable() {
        this.viewManager.register();
        // We will add more here in the next steps...
    }

    @NotNull
    public ViewManager getViewManager() {
        return this.viewManager;
    }
}
```

---

### Step 2: Creating Your `View` Class

A `View` is a class that defines the structure and content of your GUI. Let's create a new class called `WelcomeView`. Since this view won't need any special data passed to it when it opens, we'll use `Void` for the props type. Alternatively if your view does not require props, you can use the `ProplessView` to avoid the usage of generics, but for this example we'll continue to use `View`.

```java
// src/main/java/com/yourplugin/gui/WelcomeView.java

import dev.mckelle.gui.paper.view.View;

public final class WelcomeView extends View<Void> {
    // We'll fill this in next.
}
```

---

### Step 3: Initializing the View (`init`)

The `init` method is called once, right before the view is rendered for the first time. It's the perfect place to set the inventory's title and size. Let's give our GUI a title and make it 3 rows tall (27 slots).

```java
// Inside WelcomeView.java

import dev.mckelle.gui.paper.context.InitContext;
import net.kyori.adventure.text.Component;
import org.jetbrains.annotations.NotNull;

// ...

@Override
public void init(@NotNull final InitContext<Void> context) {
    context.setTitle(Component.text("Welcome!"));
    context.setSize(3); // 3 rows
}
```

---

### Step 4: Rendering Content (`render`)

The `render` method is where you define what appears in the GUI. It runs every time the view needs to be updated. For now, we'll just place a single, static item in the center slot (`x = 4`, `y = 1`, which is slot 13) of our 3-row inventory.

```java
// Inside WelcomeView.java

import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

// ...

@Override
public void render(@NotNull final RenderContext<Void> context) {
    context.set(4, 1, PaperComponents.item(() -> {
        final ItemStack itemStack = new ItemStack(Material.DIAMOND);

        itemStack.editMeta(itemMeta -> 
            itemMeta.displayName(Component.text("Hello, Ravioli Views!"))
        );

        return itemStack;
    }));
}
```

---

### Step 5: Registering the `View`

Before you can open a view, you must register its class with the `ViewManager`. Go back to your `onEnable` method and register `WelcomeView`.

```java
// In your main plugin class

// ...

@Override
public void onEnable() {
    this.viewManager.register();

    // Register your new view
    this.viewManager.registerView(new WelcomeView());
}
```

---

### Step 6: Opening the `View`

To open the GUI for a player, you just need your `ViewManager` instance, the `Player` object, and the class of the `View` you want to open.

```java
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public void openMyGuiForPlayer(@NotNull final Player player) {
    // Get your ViewManager instance (e.g., from your main plugin class)
    final ViewManager viewManager = this.plugin.getViewManager();

    viewManager.openView(WelcomeView.class, player);
}
```

### All Done!

Congratulations! You've created and displayed your first GUI. When you call the method from the last step, the player will see your new inventory.

Now that you know how to display static content, let's learn how to make it interactive on the **[Handling Player Interaction](https://github.com/Kazzababe/ravioli-views/wiki/Handling-Player-Interaction)** page.