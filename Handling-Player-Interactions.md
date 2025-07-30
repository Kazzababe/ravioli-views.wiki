# Handling Player Interaction

In the last guide, we created a static view. Now, let's make it interactive by responding to player clicks. Ravioli Views handles this with a simple and powerful callback system.

### Prerequisites

This guide assumes you have completed the **[Your First View](https://github.com/Kazzababe/ravioli-views/wiki/Your-First-View)** tutorial.

---

### The `ClickHandler`

To make an item clickable, you use an overloaded version of the `context.set()` method that accepts a third argument: a `ClickHandler`.

A `ClickHandler` is a lambda function that executes when a player clicks the item in that slot. It receives a `ClickContext` object, which contains useful information about the interaction.

```java
// The basic signature
context.set(slot, item, (clickContext) -> {
    // Your logic here...
});
```

---

### Step 1: Modifying the `render` Method

Let's update the `WelcomeView` from the previous tutorial. We'll add a click handler to the diamond item that sends the player a message and plays a sound.

```java
// Inside WelcomeView.java

import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.Sound;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

// ...

@Override
public void render(@NotNull final RenderContext<Void> context) {
    final Player player = context.getViewer();

    context.set(4, 1, PaperComponents.item(() -> {
        final ItemStack itemStack = new ItemStack(Material.DIAMOND);

        itemStack.editMeta(itemMeta -> 
            itemMeta.displayName(Component.text("Click Me!"))
        );

        return itemStack;
    }), (clickContext) -> {
        player.sendMessage(Component.text("You clicked the diamond!"));
    });
}
```

---

### Step 2: Understanding the `ClickContext`

The `ClickContext` object passed to your handler is a wrapper around Bukkit's `InventoryClickEvent`. It provides convenient access to essential information:

-   `clickContext.getViewer()`: Returns the `Player` who clicked.
-   `clickContext.getEvent()`: Returns the raw Bukkit `InventoryClickEvent` if you need more advanced details like the click type (left-click, shift-click, etc.).

For most cases, getting the viewer is all you need although `RenderContext#getViewer` will reference the same player as views function on a per-player basis.

---

### The Complete `WelcomeView`

Here is the full code for your interactive `WelcomeView`.

```java
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.context.InitContext;
import dev.mckelle.gui.paper.context.RenderContext;
import dev.mckelle.gui.paper.view.View;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.Sound;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

public final class WelcomeView extends View<Void> {
    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.setTitle(Component.text("Welcome!"));
        context.setSize(3); // 3 rows
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final Player player = context.getViewer();

        context.set(4, 1, PaperComponents.item(() -> {
            final ItemStack itemStack = new ItemStack(Material.DIAMOND);
            
            itemStack.editMeta(itemMeta -> 
                itemMeta.displayName(Component.text("Click Me!"))
            );

            return itemStack;
        }), (clickContext) -> {
            player.sendMessage(Component.text("You clicked the diamond!"));
        });
    }
}
```

### All Done!

That's it! When you run your plugin and open the view, clicking the diamond will now trigger your custom logic.

Now that you can handle player input, it's time to learn how to manage data that changes over time. Head to the **[Managing State with Hooks](https://github.com/Kazzababe/ravioli-views/wiki/Managing-State-with-Hooks)** page to see how to make your GUIs truly reactive.