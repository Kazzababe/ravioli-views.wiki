# Creating Your Own Components

While Ravioli Views provides powerful built-in components, its true strength lies in your ability to create your own. Building custom, reusable components is the best way to keep your code organized, maintainable, and easy to read.

A component is simply a class that encapsulates a piece of UI logic and rendering.

---

### The Anatomy of a Component

Every custom component you create will follow a consistent structure.

1.  **Extend `ViewComponent`**: Your class must extend `ViewComponent`. It's common to pass data to your component through its constructor.

2.  **Implement `getWidth()` and `getHeight()`**: Every component must declare its dimensions. These methods return the width and height of the component's grid.

3.  **Implement `render()`**: This is where the component's logic lives. Inside this method, you use `context.set()` to place `ViewRenderable`s (like items) or other child components within the component's own grid. The coordinates are relative to the component's origin.

---

### ⚠️ Reconciliation and Optimization

The library's rendering engine (the "reconciler") is designed for performance. To avoid screen flicker, it intelligently determines what has actually changed between renders.

#### `ViewComponent` vs. `ViewRenderable`

It is critical to understand the difference between these two concepts:

-   A **`ViewComponent`** is a logical piece of your UI that contains rendering logic. Its job is to translate its state and props into a final, displayable output. Think of it as a blueprint.

-   A **`ViewRenderable`** is the final, concrete output produced by a component. It is the "thing" that can actually be drawn in a slot, like an `ItemStack`. The reconciler does not care about your components; it **only** cares about the `ViewRenderable`s they produce.

#### How Reconciliation Works

On each re-render, the reconciler compares the new `ViewRenderable` objects your component produces with the ones from the previous render using the standard Java `.equals()` method.

An inventory slot is only physically updated if the new `ViewRenderable` is not `equal` to the old one.

This means that for optimal performance, your component should produce an identical `ViewRenderable` if its inputs (state and props) have not changed. The `PaperComponents.ItemRenderable` is a Java `record`, which automatically provides a correct `.equals()` implementation based on its contents. This allows the reconciler to efficiently skip updates for unchanged items.

---

### Example: A `PlayerStat` Component

Let's define a reusable component that displays a player's statistic (like health or hunger) with an icon. This example demonstrates passing data through the constructor and using that data to produce a final, renderable item.

```java
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.ViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

import java.util.function.Supplier;

public final class PlayerStat extends ViewComponent<Void> {
    private final Material icon;
    private final String label;
    private final Supplier<String> valueSupplier;

    public PlayerStat(
        @NotNull final Material icon,
        @NotNull final String label,
        @NotNull final Supplier<String> valueSupplier
    ) {
        this.icon = icon;
        this.label = label;
        this.valueSupplier = valueSupplier;
    }

    @Override
    public int getWidth() {
        return 1;
    }

    @Override
    public int getHeight() {
        return 1;
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        // This component's render method produces a single, final ViewRenderable.
        // If the value from the supplier changes on a re-render, a new, non-equal
        // ItemRenderable will be created, and the reconciler will update the slot.
        context.set(0, 0, PaperComponents.item(() -> {
            final ItemStack itemStack = new ItemStack(this.icon);
            final String value = this.valueSupplier.get();

            itemStack.editMeta(meta -> 
                meta.displayName(Component.text(this.label + ": " + value))
            );

            return itemStack;
        }));
    }
}
```

---

### Using Your Custom Component

Now, you can use your `PlayerStat` component in a parent `View`. The parent can use its own state to dynamically create and place these components.

```java
// In a parent View's render method...

@Override
public void render(@NotNull final RenderContext<Void> context) {
    final Player player = context.getViewer();

    // This hook will cause this render method to run every second.
    // Needed if we want live stat updates as these value are not derived from state
    // For optimization purposes you could create your own hook that does use a state value as state changes only trigger re-renders if their value changes
    Hooks.useUpdateTimer(context, Duration.ofSeconds(1));

    // 1. Create instances of your custom component, passing data via the constructor.
    final PlayerStat healthComponent = new PlayerStat(
        Material.RED_DYE,
        "Health",
        () -> String.format("%.1f", player.getHealth())
    );
    final PlayerStat hungerComponent = new PlayerStat(
        Material.COOKED_BEEF,
        "Hunger",
        () -> String.valueOf(player.getFoodLevel())
    );

    // 2. Place the components in the view's grid.
    context.set(3, 1, healthComponent);
    context.set(5, 1, hungerComponent);
}
```