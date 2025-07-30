# Hooks Reference

Hooks are functions that let you "hook into" the lifecycle and state features of Ravioli Views from within your `render` method. They are the primary tool for adding interactivity, managing side effects, and optimizing performance.

This page serves as a reference for the default hooks provided by the library.

### The Rules of Hooks

To ensure that state is preserved correctly between re-renders, you must follow these two rules:

1.  **Only call Hooks at the top level of your `render` method.** Do not call them inside loops, conditions, or nested functions.
2.  **Only call Hooks from within a `View` or `ViewComponent`'s `render` method.**

---

### Table of Contents

-   [`useTimer`](#usetimer)
-   [`useUpdateTimer`](#useupdatetimer)
-   [`useMemo`](#usememo)
-   [`useCallback`](#usecallback)
-   [`useCooldown`](#usecooldown)
-   [Creating Your Own Hooks](#creating-your-own-hooks)

---

### `useTimer`

Sets up a timer that runs a given task at a regular interval. This is a general-purpose hook for any logic that needs to repeat.

The timer is automatically started when the component mounts and is cancelled when the component unmounts, preventing memory leaks.

**Signature:**
```java
void useTimer(@NotNull IRenderContext<?, ?, ?> context, @NotNull Runnable task, @NotNull Duration interval)
```

**Example: A Repeating Message**
This component sends a message to the player every 10 seconds.

```java
// Inside a component's render method...
@Override
public void render(@NotNull final RenderContext<Void> context) {
    final Player player = context.getViewer();

    // This hook will run the provided task every 10 seconds.
    Hooks.useTimer(
        context,
        () -> player.sendMessage("This message repeats!"),
        Duration.ofSeconds(10)
    );

    // ... your other render logic ...
}
```

---

### `useUpdateTimer`

A specialized version of `useTimer` that requests a view update at a regular interval. This is the simplest way to create a component that needs to refresh its display periodically, for example, to show dynamic player stats or a countdown.

**Signature:**
```java
void useUpdateTimer(@NotNull IRenderContext<?, ?, ?> context, @NotNull Duration interval)
```

**Example: A Clock Component**
This component displays the current time and updates itself every second.

```java
// Inside a component's render method...
@Override
public void render(@NotNull final RenderContext<Void> context) {
    // This hook will cause this render method to re-run every second.
    Hooks.useUpdateTimer(context, Duration.ofSeconds(1));

    final DateTimeFormatter timeFormatter = DateTimeFormatter.ofPattern("HH:mm:ss");
    final String currentTime = LocalTime.now().format(timeFormatter);

    context.set(4, 1, PaperComponents.item(() -> {
        final ItemStack clockItem = new ItemStack(Material.CLOCK);
        clockItem.editMeta(meta -> meta.displayName(Component.text("Current Time: " + currentTime)));
        return clockItem;
    }));
}
```

---

### `useMemo`

Memoizes a computed value. This hook will re-calculate the value only when one of its dependencies has changed. It is a powerful performance optimization tool for avoiding expensive calculations on every single render.

**Signature:**
```java
@NotNull T useMemo(@NotNull IRenderContext<?, ?, ?> context, @NotNull Supplier<@NotNull T> valueFactory, @NotNull List<?> dependencies)
```

**Example: Filtering a Large List**
Imagine you have a large list of items and need to display a filtered version of it. Without `useMemo`, the expensive filtering operation would run on every render. With `useMemo`, it only runs when the original list or the filter text actually changes.

```java
@Override
public void render(@NotNull final RenderContext<Void> context) {
    final State<List<ItemStack>> allItems = context.useState(/* ... a very large list ... */);
    final State<String> filterText = context.useState("");

    // This expensive filtering logic only runs when `allItems` or `filterText` changes.
    final List<ItemStack> filteredItems = Hooks.useMemo(context,
        () -> {
            System.out.println("Performing expensive filter...");
            return allItems.get().stream()
                .filter(item -> item.displayName().toString().contains(filterText.get()))
                .collect(Collectors.toList());
        },
        // The dependency array:
        List.of(allItems.get(), filterText.get())
    );

    // ... render the `filteredItems` ...
}
```

---

### `useCallback`

Memoizes a callback function. This is a specialized version of `useMemo`. It returns the *same function instance* across re-renders as long as its dependencies have not changed.

This is primarily a performance optimization for when you are passing callbacks down to child components.

**Signature:**
```java
@NotNull T useCallback(@NotNull IRenderContext<?, ?, ?> context, @NotNull T callback, @NotNull List<?> dependencies)
```

---

### `useCooldown`

A specialized hook for managing a time-based cooldown. It encapsulates all the necessary state and effect logic for tracking whether an action is ready to be performed again.

It returns a `Cooldown` object with two methods:
-   `isReady()`: Returns `true` if the cooldown is not active.
-   `trigger()`: Starts the cooldown.

**Signature:**
```java
@NotNull Cooldown useCooldown(@NotNull IRenderContext<?, ?, ?> context, @NotNull Duration duration)
```

**Example: A Daily Reward Claim**
This example shows a button that can only be clicked once every 24 hours.

```java
@Override
public void render(@NotNull final RenderContext<Void> context) {
    // Set up a 24-hour cooldown.
    final Hooks.Cooldown dailyRewardCooldown = Hooks.useCooldown(context, Duration.ofHours(24));

    if (dailyRewardCooldown.isReady()) {
        context.set(4, 1,
            PaperComponents.item(() -> {
                final ItemStack itemStack = new ItemStack(Material.CHEST);
                itemStack.editMeta(meta -> meta.displayName(Component.text("§aClaim Daily Reward")));
                return itemStack;
            }),
            (click) -> {
                // Give the player their reward...
                context.getViewer().getInventory().addItem(new ItemStack(Material.DIAMOND));
                
                // Start the cooldown.
                dailyRewardCooldown.trigger();
            }
        );
    } else {
        context.set(4, 1,
            PaperComponents.item(() -> {
                final ItemStack itemStack = new ItemStack(Material.BARRIER);
                itemStack.editMeta(meta -> meta.displayName(Component.text("§cCome back later!")));
                return itemStack;
            })
        );
    }
}
```

---

### Creating Your Own Hooks

A powerful feature of the hooks pattern is **composition**. You can create your own custom hooks by combining the basic hooks (`useState`, `useEffect`, `useRef`, etc.) into a new, reusable function.

A custom hook is just a static method whose name starts with `use` and that calls other hooks internally. This naming convention is not enforce by the library but rather encouraged to remain consistent with the naming conventions utilized in the library itself. This is the best way to extract and reuse complex stateful logic between different components.

**Example: A `useToggle` Hook**

Let's create a simple `useToggle` hook that manages a boolean state and provides a convenient `toggle` function.

```java
// In your own Hooks utility class, or alongside the default ones.

import dev.mckelle.gui.api.state.BooleanState;
import dev.mckelle.gui.api.context.IRenderContext;
import org.jetbrains.annotations.NotNull;

public final class CustomHooks {
    /**
     * A custom hook to manage a boolean toggle state.
     *
     * @param context The render context.
     * @param initialValue The initial state of the toggle.
     * @return A {@link BooleanState} with its convenient {@code .toggle()} method.
     */
    public static @NotNull BooleanState useToggle(
        @NotNull final IRenderContext<?, ?, ?> context,
        final boolean initialValue
    ) {
        // It's just a wrapper around a basic hook!
        return context.useState(initialValue);
    }
}
```

While this example is simple, you can create much more complex hooks (like `useCooldown`) to encapsulate logic for fetching data, managing form state, or anything else you can imagine.