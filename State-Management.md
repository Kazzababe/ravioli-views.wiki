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

### All Methods

| Method | Description |
|---|---|
| `get()` | Returns the current value (may be null) |
| `set(T value)` | Updates the value and triggers a re-render if the new value differs from the current value (compared via `Objects.equals`) |
| `isPresent()` | Returns `true` if the value is non-null |
| `isEmpty()` | Returns `true` if the value is null |
| `isEqual(Object other)` | Returns `true` if the held value equals the given object |
| `isEqual(Ref<?> other)` | Returns `true` if the held value equals the other ref's value |
| `isEqual(State<?> other)` | Returns `true` if the held value equals the other state's value |

### Specialized State Types

When you call `context.useState()` with a primitive-compatible initial value, the framework returns a specialized subclass with convenience methods. You can assign directly to the specialized type:

```java
final IntegerState count = context.useState(0);
count.increment();
```

#### `BooleanState` (extends `State<Boolean>`)

| Method | Description |
|---|---|
| `toggle()` | Flips `true` → `false` or `false` → `true`, triggering a re-render |

#### `IntegerState` (extends `State<Integer>`)

| Method | Description |
|---|---|
| `increment()` | Adds 1 to the current value, triggering a re-render |
| `decrement()` | Subtracts 1 from the current value, triggering a re-render |
| `add(int amount)` | Adds the given amount (can be negative), triggering a re-render |

#### `LongState` (extends `State<Long>`)

| Method | Description |
|---|---|
| `increment()` | Adds 1 to the current value, triggering a re-render |
| `decrement()` | Subtracts 1 from the current value, triggering a re-render |
| `add(long amount)` | Adds the given amount (can be negative), triggering a re-render |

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

### All Methods

| Method | Description |
|---|---|
| `get()` | Returns the current value (may be null) |
| `set(T value)` | Updates the value silently (no re-render triggered) |
| `isPresent()` | Returns `true` if the value is non-null |
| `isEmpty()` | Returns `true` if the value is null |
| `isEqual(Object other)` | Returns `true` if the held value equals the given object |
| `isEqual(Ref<?> other)` | Returns `true` if the held value equals the other ref's value |
| `isEqual(State<?> other)` | Returns `true` if the held value equals the other state's value |

### Specialized Ref Types

#### `BooleanRef` (extends `Ref<Boolean>`)

| Method | Description |
|---|---|
| `toggle()` | Flips `true` → `false` or `false` → `true` (no re-render) |

#### `IntegerRef` (extends `Ref<Integer>`)

| Method | Description |
|---|---|
| `increment()` | Adds 1 to the current value (no re-render) |
| `decrement()` | Subtracts 1 from the current value (no re-render) |
| `add(int amount)` | Adds the given amount (can be negative, no re-render) |

#### `LongRef` (extends `Ref<Long>`)

| Method | Description |
|---|---|
| `increment()` | Adds 1 to the current value (no re-render) |
| `decrement()` | Subtracts 1 from the current value (no re-render) |
| `add(long amount)` | Adds the given amount (can be negative, no re-render) |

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

In cases where auto-batching doesn't apply (e.g., updating state from an external callback that isn't wrapped by the framework), you can manually batch:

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
