# Component Composability

Component Composability is the core architectural principle of Ravioli Views. It is the practice of building complex UIs by combining small, independent, and reusable components. Instead of writing one massive `render` method for an entire screen, you break the UI down into logical pieces.

This makes your code more readable, reusable, and easier to debug.

---

### The Goal

We will build a simple "Profile" view that is composed of two smaller, custom components:
1.  `PlayerHead`: A component that displays a player's head.
2.  `StatDisplay`: A component that displays a player's health and hunger.

By the end, you'll see how the main `ProfileView` simply arranges these smaller components and passes them data (props) without needing to know how they work internally.

---

### Step 1: The Child Components

First, create the two simple components we'll be using. Note that their constructors are empty. They are designed to receive their data via props during the render phase.

**`PlayerHead.java`**
This component is designed to receive a `Player` as a prop and render their skull. It has a size of 1x1.

```java
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.ViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.meta.SkullMeta;
import org.jetbrains.annotations.NotNull;

import java.util.Objects;

public final class PlayerHead extends ViewComponent<PlayerHead.Props> {
    @Override
    public void render(@NotNull final RenderContext<Props> context) {
        final Props props = Objects.requireNonNull(context.getProps());
        final Player player = props.player();
        
        context.set(0, 0, PaperComponents.item(() -> {
            final ItemStack head = new ItemStack(Material.PLAYER_HEAD);

            head.editMeta(SkullMeta.class, (itemMeta) -> 
                itemMeta.setOwningPlayer(player)
            );

            return head;
        }));
    }

    public record Props(@NotNull Player player) {

    }
}
```

**`StatDisplay.java`**
This component receives a `Player` as a prop and displays their health and hunger. It has a size of 2x1.

```java
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.ViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

import java.util.Objects;

public final class StatDisplay extends ViewComponent<StatDisplay.Props> {
    @Override
    public void render(@NotNull final RenderContext<Props> context) {
        final Props props = Objects.requireNonNull(context.getProps());
        final Player player = props.player();
        
        context.set(0, 0, PaperComponents.item(() -> {
            final ItemStack health = new ItemStack(Material.RED_DYE);

            health.editMeta((itemMeta) -> 
                itemMeta.displayName(Component.text("Health: " + player.getHealth()))
            );

            return health;
        }));
        context.set(1, 0, PaperComponents.item(() -> {
            final ItemStack hunger = new ItemStack(Material.COOKED_BEEF);

            hunger.editMeta((itemMeta) -> 
                itemMeta.displayName(Component.text("Hunger: " + player.getFoodLevel()))
            );

            return hunger;
        }));
    }

    @Override
    public int getWidth() {
        return 2;
    }

    public record Props(@NotNull Player player) {

    }
}
```

---

### Step 2: The Parent `View` (The Composer)

Now, the `ProfileView`'s job is to compose these components. It will create instances of them and then use the special `context.set(x, y, component, props)` method to place them and pass down the necessary data.

```java
// In your ProfileView.java

import dev.mckelle.gui.paper.context.RenderContext;
import dev.mckelle.gui.paper.view.View;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public final class ProfileView extends View<Void> {
    // ... init method ...

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final Player player = context.getViewer();

        // The ProfileView's only job is to compose other components.
        final PlayerHead headComponent = new PlayerHead();
        final StatDisplay statComponent = new StatDisplay();

        // Place the components and pass the player object as props.
        context.set(1, 1, headComponent, player);
        context.set(3, 1, statComponent, player);
    }
}
```

---

### ⚠️ Understanding Component Placement

The parent component's only responsibility is to **declare** which child components it wants to display and **where** to place them using `context.set(x, y, component, props)`. The library's internal rendering engine handles calling the child's `render` method at the appropriate time and providing it with the props you passed.

#### Component Origin

When you call `context.set(x, y, myComponent, myProps)`, you are defining the **origin** (the top-left corner) of `myComponent` to be at the coordinate `(x, y)` within the parent's grid.

This has a critical consequence: **a single slot in the parent can only be the origin for one component.**

For example, this is **invalid** and will lead to unexpected behavior, as both components are trying to originate from the same slot `(1, 1)`:

```java
// ❌ INVALID CODE
context.set(1, 1, new PlayerHead(), player);
context.set(1, 1, new StatDisplay(), player); // This will overwrite the PlayerHead
```

This limitation is intentional. It encourages good design where components are properly composed and don't overlap in the layout.