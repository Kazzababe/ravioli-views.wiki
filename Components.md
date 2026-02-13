# Custom Components

Components are reusable UI building blocks that encapsulate rendering logic, state, and behavior. They work just like views — with their own `render()` method and isolated hook state — but are designed to be composed inside views or other components.

## Component Base Classes

| Class | Use When |
|---|---|
| `ViewComponent<D>` | Your component accepts props of type `D` |
| `ProplessViewComponent` | Your component doesn't need props (shorthand for `ViewComponent<Void>`) |

## Creating a Component

A component defines three things:

1. **`render(RenderContext<D>)`** — Declare what the component looks like
2. **`getWidth()`** — How many columns the component occupies
3. **`getHeight()`** — How many rows the component occupies

```java
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.ProplessViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

public final class BorderComponent extends ProplessViewComponent {
    private final int width;
    private final int height;

    public BorderComponent(final int width, final int height) {
        this.width = width;
        this.height = height;
    }

    @Override
    public int getWidth() {
        return this.width;
    }

    @Override
    public int getHeight() {
        return this.height;
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final ItemStack pane = new ItemStack(Material.GRAY_STAINED_GLASS_PANE);

        for (int x = 0; x < this.width; x++) {
            for (int y = 0; y < this.height; y++) {
                if (x == 0 || x == this.width - 1 || y == 0 || y == this.height - 1) {
                    context.set(x, y, PaperComponents.item(pane));
                }
            }
        }
    }
}
```

## Using Components

Place a component into a view or parent component using `context.set()`:

```java
@Override
public void render(@NotNull final RenderContext<Void> context) {
    // Place at position (0, 0) — top-left corner
    context.set(0, 0, new BorderComponent(9, 6));
}
```

## Components with Props

Define a props type and pass data when placing the component:

```java
public record ButtonProps(String label, Material icon, Runnable onClick) {}

public final class ButtonComponent extends ViewComponent<ButtonProps> {

    public ButtonComponent() {
        super(null);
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
    public void render(@NotNull final RenderContext<ButtonProps> context) {
        final ButtonProps props = context.getProps();
        final ItemStack item = new ItemStack(props.icon());

        item.editMeta((itemMeta) -> itemMeta.displayName(Component.text(props.label())));

        context.set(0, 0, PaperComponents.item(item), (click) -> {
            props.onClick().run();
        });
    }
}
```

Use it:

```java
context.set(4, 5, new ButtonComponent(), new ButtonProps("Buy", Material.EMERALD, () -> {
    // purchase logic
}));
```

## Component Keys

When you have multiple instances of the same component type, use a **key** to give each one a stable identity. This ensures the framework correctly preserves state across re-renders.

```java
// Without keys — state may get mixed up between instances
context.set(0, 0, new TabComponent());
context.set(1, 0, new TabComponent());

// With keys — each instance maintains its own state
context.set(0, 0, new TabComponent("tab-weapons"));
context.set(1, 0, new TabComponent("tab-armor"));
```

Set the key via the constructor:

```java
public final class TabComponent extends ProplessViewComponent {
    public TabComponent(String key) {
        super(key);
    }
    // ...
}
```

## Components Have Isolated Hook State

Each component instance has its own hook state, completely independent from the parent view or sibling components:

```java
public final class CounterButton extends ProplessViewComponent {
    public CounterButton(@Nullable final String key) {
        super(key);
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
        // Each CounterButton instance has its own `count`
        final State<Integer> count = context.useState(0);
        final ItemStack item = new ItemStack(Material.STONE_BUTTON);

        item.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Count: " + count.get())));

        context.set(0, 0, PaperComponents.item(item), (click) -> {
            count.set(count.get() + 1);
        });
    }
}
```

## Coordinate System

Components render into a **local coordinate space**. `(0, 0)` is the top-left of the component's allocated area, not the top-left of the inventory. The framework translates local coordinates to absolute inventory slots automatically.

```java
// In a 3x2 component placed at (2, 1) in the parent:
context.set(0, 0, item);  // Maps to slot (2, 1) in the inventory
context.set(1, 0, item);  // Maps to slot (3, 1) in the inventory
context.set(0, 1, item);  // Maps to slot (2, 2) in the inventory
```

## Builder Pattern

Components can implement `ViewComponentBase.Builder` for a fluent construction API. The built-in components ([LayoutContainerViewComponent](LayoutContainerViewComponent), [PaginatedContainerViewComponent](PaginatedContainerViewComponent), [VirtualContainerViewComponent](VirtualContainerViewComponent)) all use this pattern.

```java
public final class MyComponent extends ProplessViewComponent {
    // ...

    public static final class Builder implements ViewComponentBase.Builder<Builder, MyComponent> {
        private int size = 1;

        public Builder size(int size) {
            this.size = size;
            return this;
        }

        @Override
        public MyComponent build() {
            return new MyComponent(this.size);
        }

        @Override
        public Builder key(String key) {
            // store key...
            return this;
        }
    }
}
```

## Next Steps

- **[LayoutContainerViewComponent](LayoutContainerViewComponent)** — Built-in mask-driven layouts
- **[PaginatedContainerViewComponent](PaginatedContainerViewComponent)** — Built-in paginated lists
- **[VirtualContainerViewComponent](VirtualContainerViewComponent)** — Built-in editable slots
- **[Hooks](Hooks)** — Full hooks reference for use inside components
