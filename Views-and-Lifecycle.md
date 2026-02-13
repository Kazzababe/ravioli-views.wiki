# Views & Lifecycle

A **View** is the top-level container for a GUI screen. Every view follows a three-phase lifecycle: **init → render → close**.

## View Base Classes

| Class | Use When |
|---|---|
| `View<D>` | Your view needs input data (props) of type `D` |
| `ProplessView` | Your view doesn't need any input data (shorthand for `View<Void>`) |

```java
// View that accepts props
public class ShopView extends View<Props> { ... }

// View without props
public class SettingsView extends ProplessView { ... }
```

## Lifecycle Phases

### 1. `init(InitContext<D>)`

Called **once** before the inventory is created. Use it to configure the GUI's size, title, and inventory type.

```java
@Override
public void init(@NotNull final InitContext<Props> context) {
    context.size(6);                                    // 6 rows
    context.title("Shop: " + context.getProps().name()); // dynamic title
}
```

**Available methods on `InitContext`:**

| Method | Description |
|---|---|
| `size(int rows)` | Set rows (1–6). Also accepts slot counts that are multiples of 9. |
| `title(String)` | Set the inventory title as a plain string |
| `title(Component)` | Set the inventory title as an Adventure component |
| `chest(int rows)` | Set type to CHEST with the given rows |
| `hopper()` | Use a Hopper inventory (5×1) |
| `dispenser()` | Use a Dispenser inventory (3×3) |
| `dropper()` | Use a Dropper inventory (3×3) |
| `type(InventoryType)` | Set an arbitrary inventory type |
| `getViewer()` | Get the `Player` who will see this GUI |
| `getProps()` | Get the props passed via `openView()` |

### 2. `render(RenderContext<D>)`

Called on **every state change**. This is where you declare what the UI looks like. The framework diffs the output and only updates slots that actually changed.

```java
@Override
public void render(@NotNull final RenderContext<Props> context) {
    final IntegerState page = context.useState(0);

    // Declare items, components, click handlers...
    context.set(0, PaperComponents.item(borderStack));
    context.set(4, 2, PaperComponents.item(buyButton), (click) -> {
        // handle purchase
    });
}
```

> **Key principle:** `render()` is declarative. Don't think of it as "set this slot once" — think of it as "this is what the UI looks like right now, given the current state." The framework calls `render()` again whenever state changes and efficiently patches only what's different.

**Available methods on `RenderContext`:** see [Hooks](Hooks) for the full hook API, and [Rendering & Reconciliation](Rendering-and-Reconciliation) for the `set()` method variants.

### 3. `close(CloseContext<D>)`

Called when the player closes the inventory or disconnects. Use it for cleanup.

```java
@Override
public void close(@NotNull final CloseContext<Props> context) {
    final Player player = context.getViewer();
    final Props props = context.getProps();
    final Inventory inventory = context.getInventory();

    // Save data, log, etc.
}
```

> **Tip:** You can also use `useEffect` with an empty dependency list as an alternative to `close()`. The cleanup function returned by the effect runs when the view unmounts (closes), giving you access to hooks and render-scoped state that `close()` doesn't have:
> ```java
> context.useEffect(() -> {
>     // Setup runs on mount...
>     return () -> {
>         // Cleanup runs on close — works like an onClose callback
>         savePlayerData(context.getViewer());
>     };
> }, Collections.emptyList());
> ```

## Supported Inventory Types

| Type | Dimensions | Init Method |
|---|---|---|
| **CHEST** | 9 × 1–6 rows | `context.size(rows)` or `context.chest(rows)` |
| **HOPPER** | 5 × 1 | `context.hopper()` |
| **DISPENSER** | 3 × 3 | `context.dispenser()` |
| **DROPPER** | 3 × 3 | `context.dropper()` |

```java
// Hopper GUI
@Override
public void init(@NotNull final InitContext<Void> context) {
    context.hopper();
    context.title("Select an Option");
}

// Dropper GUI
@Override
public void init(@NotNull final InitContext<Void> context) {
    context.dropper();
    context.title("3x3 Grid");
}
```

## Props

Props let you pass data into a view when opening it. Define a view with a typed parameter:

```java

public class ShopView extends View<ShopView.Props> {

    @Override
    public void init(@NotNull final InitContext<Props> context) {
        final Props props = context.getProps();

        context.size(6);
        context.title("Shop: " + props.category());
    }

    @Override
    public void render(@NotNull final RenderContext<Props> context) {
        final Props props = context.getProps();
        // Use props.category(), props.startPage(), etc.
    }
    
    public record Props(String category, int startPage) {

    }
}
```

Open it with props:

```java
viewManager.openView(ShopView.class, player, new ShopView.Props("weapons", 0));
```

## Context Summary

| Context | When | Key Methods |
|---|---|---|
| `InitContext<D>` | Before first render | `size()`, `title()`, `chest()`, `hopper()`, `getViewer()`, `getProps()` |
| `RenderContext<D>` | Every render | `useState()`, `useRef()`, `useEffect()`, `set()`, `batch()`, `getViewer()`, `getProps()`, `getInventory()`, `getPlugin()`, `updateTitle()` |
| `ClickContext` | On slot click | `getViewer()`, `getClickType()`, `getCursorItem()` |
| `CloseContext<D>` | On close/quit | `getViewer()`, `getProps()`, `getInventory()` |

## Next Steps

- **[State Management](State-Management)** — `State<T>`, `Ref<T>`, and auto-batching
- **[Hooks](Hooks)** — Effects, timers, memoization, and event listeners
- **[Components](Components)** — Build reusable UI building blocks
