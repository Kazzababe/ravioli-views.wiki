# Debugging

Ravioli Views includes built-in tools for tracing renders, detecting runaway re-render loops, and diagnosing common issues.

## ViewDebug & RenderDebugOptions

Configure debug options globally using `ViewDebug.configure()`. This is typically done once in your plugin's `onEnable()`:

```java
import dev.mckelle.gui.core.ViewDebug;
import dev.mckelle.gui.core.RenderDebugOptions;

ViewDebug.configure(RenderDebugOptions.builder()
    .trace(true)
    .logRenders(true)
    .maxRenders(50)
    .onMaxRenders((count) -> {
        Bukkit.getLogger().severe("Runaway render detected! " + count + " renders in one cycle.");
    })
    .build()
);
```

### RenderDebugOptions

| Option | Default | Description |
|---|---|---|
| `trace(boolean)` | `false` | When enabled, logs the render path of every component during each render cycle. Useful for understanding which components are re-rendering and in what order. |
| `logRenders(boolean)` | `false` | Logs each render cycle with timing information. |
| `maxRenders(int)` | `100` | Maximum number of renders allowed in a single batch cycle. If exceeded, rendering stops and `onMaxRenders` is called. This guards against infinite re-render loops. |
| `onMaxRenders(Consumer<Integer>)` | no-op | Callback invoked when the render count exceeds `maxRenders`. Receives the current render count. |

## Runaway Render Detection

A runaway render happens when a state change inside `render()` triggers another render, which triggers another, and so on. The `maxRenders` guard prevents this from freezing the server.

**Example of a runaway render:**

```java
// BAD — This causes an infinite loop!
@Override
public void render(RenderContext<Void> context) {
    State<Integer> count = context.useState(0);
    count.set(count.get() + 1);  // triggers re-render on every render!
}
```

**How to fix it:** Only mutate state inside event handlers, effects, or callbacks — never unconditionally in `render()`:

```java
// GOOD — State changes happen in response to events
@Override
public void render(RenderContext<Void> context) {
    State<Integer> count = context.useState(0);

    context.set(0, PaperComponents.item(buildItem(count.get())), (click) -> {
        count.set(count.get() + 1);  // only on click
    });
}
```

## Common Pitfalls

### 1. Mutating State in Render Without Guards

**Problem:** Calling `state.set()` unconditionally in `render()` creates an infinite loop.

**Fix:** Use `useEffect` with dependencies, or move mutations into callbacks:

```java
// Use an effect that only runs when a dependency changes
context.useEffect(() -> {
    derivedState.set(computeValue(source.get()));
    return () -> {};
}, List.of(source.get()));
```

### 2. Wrong Dependency Arrays

**Problem:** Passing the wrong dependencies to `useEffect` causes it to either never re-run or run every render.

```java
// WRONG — runs every render because a new list is created each time
context.useEffect(() -> { ... }, List.of(new ArrayList<>()));

// WRONG — never re-runs because dependencies never change
context.useEffect(() -> { ... }, Collections.emptyList());
// (Only correct if you actually want mount-only behavior)

// CORRECT — re-runs when page changes
context.useEffect(() -> { ... }, List.of(page.get()));
```

### 3. Calling Hooks Conditionally

**Problem:** Hooks must be called in the same order every render. Putting hooks inside `if` blocks or loops breaks the framework's tracking.

```java
// WRONG
if (showDetails.get()) {
    State<String> detail = context.useState(""); // breaks hook ordering
}

// CORRECT — always call the hook, conditionally use the result
State<String> detail = context.useState("");
if (showDetails.get()) {
    context.set(4, PaperComponents.item(buildDetailItem(detail.get())));
}
```

### 4. Forgetting Effect Cleanup

**Problem:** Registering listeners or tasks in `useEffect` without returning a cleanup function causes resource leaks.

```java
// WRONG — listener is never unregistered
context.useEffect(() -> {
    Bukkit.getPluginManager().registerEvents(listener, plugin);
    return () -> {};  // no cleanup!
}, Collections.emptyList());

// CORRECT
context.useEffect(() -> {
    Bukkit.getPluginManager().registerEvents(listener, plugin);
    return () -> HandlerList.unregisterAll(listener);
}, Collections.emptyList());
```

> **Tip:** Use `PaperHooks.useEvent()` instead of manual listener registration — it handles cleanup automatically.

### 5. Reading Stale Ref Values

**Problem:** `Ref<T>` values captured in a closure may become stale. Use `Ref` to always read the latest value:

```java
// CORRECT — handlerRef always reads the latest handler
Ref<Consumer<ClickContext>> handlerRef = context.useRef(defaultHandler);
handlerRef.set(currentHandler);  // update on each render

context.set(0, item, (click) -> handlerRef.get().accept(click));
```

### 6. Large Component Trees Re-rendering

**Problem:** A state change at the root causes the entire tree to re-render.

**Fix:**
- Use `Ref<T>` for data that doesn't need to trigger visual changes
- Use `useMemo` for expensive computations
- Break large views into smaller components — each component only re-renders when its own state or props change

## Disabling Debug in Production

Debug options add overhead. Disable them for production builds:

```java
// Only enable in development
if (getConfig().getBoolean("debug", false)) {
    ViewDebug.configure(RenderDebugOptions.builder()
        .trace(true)
        .logRenders(true)
        .build()
    );
}
```

## Next Steps

- **[Rendering & Reconciliation](Rendering-and-Reconciliation)** — How the render cycle works
- **[State Management](State-Management)** — Auto-batching and state types
- **[Hooks](Hooks)** — Effect cleanup and dependency management
