# Getting Started

This guide walks you through building your first Ravioli Views GUI — a simple click counter — from scratch.

## Prerequisites

- A Paper plugin project with Ravioli Views [installed](Installation)
- `ViewManager` set up in your `onEnable()` (see [Installation](Installation))

## Step 1: Create a View

A **View** is the top-level container for your GUI. Extend `ProplessView` for views that don't need any input data:

```java
import dev.mckelle.gui.paper.view.ProplessView;
import dev.mckelle.gui.paper.context.InitContext;
import dev.mckelle.gui.paper.context.RenderContext;
import org.jetbrains.annotations.NotNull;

public final class CounterView extends ProplessView {

    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.size(1);           // 1 row (9 slots)
        context.title("Counter");
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        // We'll fill this in next
    }
}
```

### What's happening?

- **`init()`** runs once before the inventory is created. Use it to set the size (in rows) and title.
- **`render()`** runs every time the UI needs to update. You declare what the UI looks like — the framework handles the rest.

## Step 2: Add State and an Item

Inside `render()`, use `useState` to create reactive state, build an `ItemStack`, and place it in the inventory:

```java
import dev.mckelle.gui.api.state.State;
import dev.mckelle.gui.paper.PaperComponents;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

import java.util.List;

@Override
public void render(@NotNull final RenderContext<Void> context) {
    final State<Integer> count = context.useState(0);

    final ItemStack diamond = new ItemStack(Material.DIAMOND);
    diamond.editMeta(meta -> {
        meta.displayName(Component.text("Clicked " + count.get() + " times"));
        meta.lore(List.of(
            Component.text("Click me!", NamedTextColor.GRAY)
        ));
    });

    context.set(4, PaperComponents.item(diamond), (click) -> {
        count.set(count.get() + 1);
    });
}
```

### What's happening?

1. **`context.useState(0)`** — Creates a reactive integer state initialized to `0`. The same state instance is returned on every re-render.
2. **`PaperComponents.item(diamond)`** — Wraps an `ItemStack` into a renderable.
3. **`context.set(4, renderable, clickHandler)`** — Places the item in slot 4 (center of row 1) with a click handler.
4. **`count.set(count.get() + 1)`** — Updates the state, which automatically triggers a re-render. On re-render, `count.get()` returns the new value and the display name updates.

## Step 3: Register and Open

In your plugin's `onEnable()`:

```java
viewManager.registerView(new CounterView());
```

Then open it for a player (e.g., from a command):

```java
viewManager.openView(CounterView.class, player);
```

## Complete Code

```java
import dev.mckelle.gui.api.state.State;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.context.InitContext;
import dev.mckelle.gui.paper.context.RenderContext;
import dev.mckelle.gui.paper.view.ProplessView;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

import java.util.List;

public final class CounterView extends ProplessView {

    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.size(1);
        context.title("Counter");
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final State<Integer> count = context.useState(0);

        final ItemStack diamond = new ItemStack(Material.DIAMOND);
        diamond.editMeta(meta -> {
            meta.displayName(Component.text("Clicked " + count.get() + " times"));
            meta.lore(List.of(
                Component.text("Click me!", NamedTextColor.GRAY)
            ));
        });

        context.set(4, PaperComponents.item(diamond), (click) -> {
            count.set(count.get() + 1);
        });
    }
}
```

## Next Steps

- **[Views & Lifecycle](Views-and-Lifecycle)** — Learn about `init`, `render`, `close`, props, and inventory types
- **[State Management](State-Management)** — Deep dive into `State<T>`, `Ref<T>`, and auto-batching
- **[Hooks](Hooks)** — Explore effects, timers, memoization, and event listeners
