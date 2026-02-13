# State Management

Ravioli Views provides two container types for managing data during a view's lifetime: **`State<T>`** for reactive data that drives the UI, and **`Ref<T>`** for mutable values that don't trigger re-renders.

## State\<T\> — Reactive Data

A `State<T>` holds a value and **automatically triggers a re-render** whenever that value changes.

```java
@Override
public void render(@NotNull final RenderContext<Void> context) {
    final State<Integer> count = context.useState(0);

    // count.get() returns the current value
    // count.set(5) updates it and triggers a re-render
}
```

### Key Methods

| Method | Description |
|---|---|
| `get()` | Returns the current value |
| `set(T value)` | Updates the value and triggers a re-render (if the value actually changed) |
| `isPresent()` | Returns `true` if the value is non-null |
| `isEmpty()` | Returns `true` if the value is null |

### Specialized State Types

For common primitives, specialized types provide convenience methods:

| Type | Extra Methods |
|---|---|
| `BooleanState` | `toggle()` |
| `IntegerState` | `increment()`, `decrement()`, `add(int)` |
| `LongState` | `increment()`, `decrement()`, `add(long)` |

```java
final State<Integer> count = context.useState(0);

// The returned State is actually an IntegerState when initialized with an int
if (count instanceof IntegerState intState) {
    intState.increment(); // equivalent to set(get() + 1)
}
```

## Ref\<T\> — Mutable, Non-Reactive

A `Ref<T>` holds a mutable value but **does NOT trigger re-renders** when changed. Use it for:

- Imperative handles (e.g., `Ref<Handle>` for paginated/virtual containers)
- Cached values that shouldn't cause re-renders
- Mutable data accessed inside callbacks

```java
@Override
public void render(@NotNull final RenderContext<Void> context) {
    final Ref<VirtualContainerViewComponent.Handle> chest = context.useRef();
    final Ref<Long> lastClickTime = context.useRef(0L);

    // chest.get() / chest.set() — no re-render triggered
}
```

### Key Methods

| Method | Description |
|---|---|
| `get()` | Returns the current value |
| `set(T value)` | Updates the value (no re-render) |
| `isPresent()` | Returns `true` if the value is non-null |
| `isEmpty()` | Returns `true` if the value is null |

### Specialized Ref Types

| Type | Extra Methods |
|---|---|
| `BooleanRef` | `toggle()` |
| `IntegerRef` | `increment()`, `decrement()`, `add(int)` |
| `LongRef` | `increment()`, `decrement()`, `add(long)` |

## When to Use Which

| Scenario | Use |
|---|---|
| Page number, selected tab, counter | `State<T>` — UI needs to react |
| Container handle, plugin reference | `Ref<T>` — just a stored reference |
| Click timestamp for debouncing | `Ref<T>` — no visual change needed |
| Toggle visibility of a section | `State<Boolean>` — UI needs to react |
| Cached computation result | `Ref<T>` or `useMemo` |

## Auto-Batching

The framework **automatically batches state updates** in most situations. When multiple `state.set()` calls happen within the same handler, they are coalesced into a **single re-render** rather than one re-render per call.

The following contexts are auto-batched:

- **Click handlers** — All `context.set(slot, item, clickHandler)` callbacks
- **Scheduler tasks** — Tasks from `useTimer`, `useUpdateTimer`, and direct scheduler usage
- **Event callbacks** — Handlers registered via `PaperHooks.useEvent()` / `usePlayerEvent()`
- **Virtual container callbacks** — `onChange` and `onBatchChange` handlers

```java
// These two state changes produce only ONE re-render
context.set(4, PaperComponents.item(stack), (click) -> {
    count.set(count.get() + 1);
    label.set("Clicked!");
    // Framework batches both — single re-render after this handler completes
});
```

### Manual Batching

In rare cases where auto-batching doesn't apply (e.g., updating state from an external callback that isn't wrapped by the framework), you can manually batch:

```java
context.batch(() -> {
    stateA.set(newValueA);
    stateB.set(newValueB);
    stateC.set(newValueC);
    // Only one re-render for all three changes
});
```

## useState vs useRef at a Glance

```java
@Override
public void render(@NotNull final RenderContext<Void> context) {
    // Reactive — changing this re-renders the view
    final State<String> title = context.useState("Hello");

    // Non-reactive — changing this does NOT re-render
    final Ref<Player> lastClicker = context.useRef();

    context.set(0, PaperComponents.item(buildItem(title.get())), (click) -> {
        lastClicker.set(click.getViewer());  // silent update
        title.set("Clicked by " + click.getViewer().getName());  // triggers re-render
    });
}
```

## Next Steps

- **[Hooks](Hooks)** — `useEffect`, `useTimer`, `useMemo`, and more
- **[Views & Lifecycle](Views-and-Lifecycle)** — The full view lifecycle
- **[Rendering & Reconciliation](Rendering-and-Reconciliation)** — How state changes become UI updates
