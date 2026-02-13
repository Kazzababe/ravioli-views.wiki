# Hooks

Hooks are functions you call inside `render()` to manage state, side effects, memoization, scheduling, and event listening. They are the primary API for adding behavior to views and components.

## Rules of Hooks

1. **Only call hooks inside `render()`** — Never call hooks in `init()`, `close()`, or outside a render cycle.
2. **Call hooks in the same order every render** — Don't put hooks inside `if` statements, loops, or early returns. The framework tracks hooks by call order.
3. **Hooks are per-component** — Each view and component has its own isolated hook state.

```java
// CORRECT
public void render(final RenderContext<Void> context) {
    final State<Integer> count = context.useState(0);
    final Ref<String> label = context.useRef("hello");
    // ...
}

// WRONG — conditional hook call
public void render(final RenderContext<Void> context) {
    final BooleanState flag = context.useState(false);

    if (flag.get()) {
        final State<Integer> count = context.useState(0); // breaks hook ordering
    }
}
```

---

## State Hooks

### `useState(T initialValue)`

Creates a reactive state. See [State Management](State-Management) for full details.

```java
State<Integer> count = context.useState(0);
State<String> name = context.useState("default");
State<Boolean> visible = context.useState(true);
```

### `useRef()` / `useRef(T initialValue)`

Creates a mutable, non-reactive reference. See [State Management](State-Management) for full details.

```java
Ref<Handle> handle = context.useRef();
Ref<Long> timestamp = context.useRef(System.currentTimeMillis());
```

---

## Effect Hook

### `useEffect(Supplier<Runnable>, List<?> dependencies)`

Runs a side effect when dependencies change. The supplier returns an optional cleanup function.

```java
context.useEffect(() -> {
    // Effect runs when dependencies change
    logger.info("Page changed to " + page.get());

    // Return cleanup (runs before next effect or on unmount)
    return () -> logger.info("Cleaning up page " + page.get());
}, List.of(page.get()));
```

**Dependency behavior:**

| Dependencies | When Effect Runs |
|---|---|
| `List.of(a, b)` | When `a` or `b` changes between renders |
| `Collections.emptyList()` | Only on mount (first render). Cleanup runs on unmount. |

**Common patterns:**

```java
// Run once on mount, clean up on unmount
context.useEffect(() -> {
    final BukkitTask task = Bukkit.getScheduler().runTaskTimer(plugin, () -> { ... }, 0, 20);

    return task::cancel;
}, Collections.emptyList());

// React to state changes
context.useEffect(() -> {
    player.sendMessage("Selection changed to: " + selected.get());

    return () -> {};
}, List.of(selected.get()));
```

---

## Async Hooks

### `useAsyncState(Supplier<T>)` / `useAsyncState(Supplier<T>, Executor)`

Runs the supplier asynchronously (on `ForkJoinPool.commonPool()` by default, or on the provided `Executor`) and stores the result in a `State<T>`. Triggers a re-render when the async computation completes. The supplier is only invoked once — subsequent renders return the same state.

```java
// Uses the common pool
final State<List<String>> leaderboard = context.useAsyncState(
    () -> database.getTopPlayers(10)
);

// Uses a custom executor
final State<List<String>> leaderboard = context.useAsyncState(
    () -> database.getTopPlayers(10),
    myExecutor
);

if (leaderboard.isEmpty()) {
    // Still loading...
    context.set(4, PaperComponents.item(loadingItem));
} else {
    // Data ready
    renderLeaderboard(context, leaderboard.get());
}
```

### `useAsyncRef(Supplier<T>)` / `useAsyncRef(Supplier<T>, Executor)`

Same as `useAsyncState`, but stores the result in a `Ref<T>` — the resolved value does **not** trigger a re-render.

```java
final Ref<PlayerStats> stats = context.useAsyncRef(
    () -> database.getStats(player)
);

// With custom executor
final Ref<PlayerStats> stats = context.useAsyncRef(
    () -> database.getStats(player),
    myExecutor
);
```

---

## Timer Hooks

### `Hooks.useTimer(RenderContext, Runnable, Duration)`

Runs a task at a fixed interval until the component unmounts. The timer is automatically cleaned up on unmount.

```java
import dev.mckelle.gui.core.hooks.Hooks;

Hooks.useTimer(context, () -> {
    player.sendMessage("Tick!");
}, Duration.ofSeconds(5));
```

### `Hooks.useUpdateTimer(RenderContext, Duration)`

Triggers a re-render at a fixed interval. Useful when you need periodic UI refreshes (e.g., displaying real-time data).

```java
Hooks.useUpdateTimer(context, Duration.ofSeconds(1));

// This render method will be called every second
final ItemStack clock = new ItemStack(Material.CLOCK);

clock.editMeta((itemMeta) -> itemMeta.displayName(
    Component.text("Time: " + LocalTime.now().format(formatter))
));
context.set(4, PaperComponents.item(clock));
```

---

## Memoization Hooks

### `Hooks.useMemo(RenderContext, Supplier<T>, List<?> dependencies)`

Returns a memoized value that only recomputes when dependencies change. Useful for expensive computations.

```java
final List<ShopItem> filteredItems = Hooks.useMemo(context, () -> {
    return allItems.stream()
        .filter((item) -> item.category().equals(category.get()))
        .sorted(Comparator.comparing(ShopItem::price))
        .toList();
}, List.of(category.get()));
```

### `Hooks.useCallback(RenderContext, T callback, List<?> dependencies)`

Returns a memoized callback reference that only changes when dependencies change. Useful for passing stable references to child components.

```java
Runnable onPurchase = Hooks.useCallback(context, () -> {
    player.sendMessage("Purchased item from page " + page.get());
}, List.of(page.get()));
```

---

## Cooldown Hook

### `Hooks.useCooldown(RenderContext, Duration)`

Creates a cooldown gate that prevents an action from being triggered too frequently.

```java
final Hooks.Cooldown cooldown = Hooks.useCooldown(context, Duration.ofSeconds(3));

context.set(4, PaperComponents.item(buttonItem), (click) -> {
    if (!cooldown.isReady()) {
        click.getViewer().sendMessage("Please wait " + cooldown.remaining().getSeconds() + "s");

        return;
    }
    cooldown.trigger();
    // Perform action...
});
```

**Cooldown API:**

| Method | Description |
|---|---|
| `isReady()` | `true` if the cooldown has elapsed |
| `trigger()` | Starts the cooldown (no-op if already on cooldown) |

---

## Event Hooks (Paper)

### `PaperHooks.useEvent(RenderContext, Class<T>, Consumer<T>)`

Registers a Bukkit event listener that is **automatically unregistered** when the view is closed.

```java
import dev.mckelle.gui.paper.PaperHooks;

PaperHooks.useEvent(context, BlockBreakEvent.class, (event) -> {
    blocksBroken.set(blocksBroken.get() + 1);
});
```

**Overloads:**

```java
// With priority
PaperHooks.useEvent(context, eventClass, handler, EventPriority.HIGH);

// With priority and ignoreCancelled
PaperHooks.useEvent(context, eventClass, handler, EventPriority.HIGH, true);
```

### `PaperHooks.usePlayerEvent(RenderContext, Class<T>, Consumer<T>)`

Like `useEvent`, but **only fires for the player viewing the GUI**. Only works with events that extend `PlayerEvent`.

```java
PaperHooks.usePlayerEvent(context, PlayerMoveEvent.class, (event) -> {
    // Only fires for the player who has this GUI open
    lastLocation.set(event.getTo());
});
```

**Overloads:**

```java
// With priority
PaperHooks.usePlayerEvent(context, eventClass, handler, EventPriority.HIGH);

// With priority and ignoreCancelled
PaperHooks.usePlayerEvent(context, eventClass, handler, EventPriority.HIGH, true);
```

---

## Quick Reference

| Hook | Returns | Re-renders? | Source |
|---|---|---|---|
| `context.useState(init)` | `State<T>` | On `set()` | `IRenderContext` |
| `context.useRef(init)` | `Ref<T>` | Never | `IRenderContext` |
| `context.useEffect(fn, deps)` | — | — | `IRenderContext` |
| `context.useAsyncState(fn)` | `State<T>` | On resolve | `IRenderContext` |
| `context.useAsyncState(fn, executor)` | `State<T>` | On resolve | `IRenderContext` |
| `context.useAsyncRef(fn)` | `Ref<T>` | Never | `IRenderContext` |
| `context.useAsyncRef(fn, executor)` | `Ref<T>` | Never | `IRenderContext` |
| `Hooks.useTimer(ctx, task, dur)` | — | — | `core` |
| `Hooks.useUpdateTimer(ctx, dur)` | — | Periodically | `core` |
| `Hooks.useMemo(ctx, fn, deps)` | `T` | — | `core` |
| `Hooks.useCallback(ctx, cb, deps)` | `T` | — | `core` |
| `Hooks.useCooldown(ctx, dur)` | `Cooldown` | — | `core` |
| `PaperHooks.useEvent(ctx, cls, fn)` | — | — | `paper` |
| `PaperHooks.usePlayerEvent(ctx, cls, fn)` | — | — | `paper` |

## Next Steps

- **[State Management](State-Management)** — Deep dive into `State<T>` and `Ref<T>`
- **[Components](Components)** — Build reusable components that use hooks
- **[Rendering & Reconciliation](Rendering-and-Reconciliation)** — How hook-driven state changes become UI updates
