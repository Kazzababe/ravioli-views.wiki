# Rendering & Reconciliation

This page explains how Ravioli Views turns your declarative `render()` method into efficient inventory updates. Understanding this system helps you write performant views and debug unexpected behavior.

## The Render Cycle

Every time state changes, the framework executes a render cycle:

```
1. State changes (e.g., count.set(5))
         │
         ▼
2. ViewReconciler creates a fresh RenderContext
         │
         ▼
3. Your view.render(context) is called
   — You declare items, components, click handlers
   — Context collects everything into maps:
     • Map<Integer, ViewRenderable> renderables
     • Map<Integer, ClickHandler> clicks
         │
         ▼
4. Reconciler diffs OLD renderables vs NEW renderables
         │
         ▼
5. Produces a Patch (list of Set and Clear operations)
         │
         ▼
6. Renderer applies the Patch to the live Bukkit Inventory
   — Only changed slots are touched
         │
         ▼
7. Effects run (mount new, cleanup old, based on dependency changes)
```

The key insight: **your `render()` method runs on every state change**, but the framework only updates the inventory slots that actually changed. This is what makes the declarative model efficient.

## Placing Items: `context.set()`

The `RenderContext` provides several overloads for placing content:

### By Slot Index

```java
// Item only
context.set(slot, renderable);

// Item with click handler (Runnable)
context.set(slot, renderable, () -> { ... });

// Item with click handler (ClickHandler)
context.set(slot, renderable, (clickContext) -> { ... });
```

### By Coordinates

```java
// Item only
context.set(x, y, renderable);

// Item with click handler (Runnable)
context.set(x, y, renderable, () -> { ... });

// Item with click handler (ClickHandler)
context.set(x, y, renderable, (clickContext) -> { ... });
```

### Placing Components

```java
// Component without props (by slot)
context.set(slot, component);

// Component with props (by coordinates)
context.set(x, y, component, props);

// Component from builder
context.set(x, y, builder.build());
```

### Coordinate System

Coordinates use a grid where `(0, 0)` is the top-left slot:

```
(0,0) (1,0) (2,0) (3,0) (4,0) (5,0) (6,0) (7,0) (8,0)
(0,1) (1,1) (2,1) (3,1) (4,1) (5,1) (6,1) (7,1) (8,1)
(0,2) (1,2) (2,2) (3,2) (4,2) (5,2) (6,2) (7,2) (8,2)
```

Slot indices map left-to-right, top-to-bottom: slot `0` = `(0,0)`, slot `1` = `(1,0)`, slot `9` = `(0,1)`, etc.

## Creating Renderables

Use `PaperComponents.item()` to wrap an `ItemStack` into a `ViewRenderable`:

```java
// Static item
ViewRenderable renderable = PaperComponents.item(new ItemStack(Material.DIAMOND));

// Supplier-based (evaluated at render time)
ViewRenderable renderable = PaperComponents.item(() -> buildDynamicItem());
```

## Click Handlers

Click handlers receive a `ClickContext` with:

| Method | Description |
|---|---|
| `getViewer()` | The `Player` who clicked |
| `getClickType()` | `ClickType` (LEFT, RIGHT, SHIFT_LEFT, etc.) |
| `getCursorItem()` | The item on the player's cursor |

```java
context.set(4, PaperComponents.item(stack), (click) -> {
    if (click.getClickType() == ClickType.RIGHT) {
        // Right-click action
    } else {
        // Left-click action
    }
});
```

All click handlers are automatically [batched](State-Management#auto-batching) — multiple state changes within a handler produce a single re-render.

## The Patch System

The reconciler compares the previous render's output with the current render's output and produces a `Patch` — a list of `Diff` operations:

| Diff Type | When |
|---|---|
| `Patch.Set(slot, renderable, click)` | A slot has new or changed content |
| `Patch.Clear(slot)` | A slot that had content no longer does |

If nothing changed between renders, the patch is empty and no inventory operations occur. This makes frequent re-renders cheap — only actual differences cost anything.

## Title Updates

You can update the inventory title dynamically from within `render()`:

```java
// String title
context.updateTitle("Page " + page.get());

// Adventure Component title (Paper-specific)
((PaperRenderContext<?>) context).updateTitle(
    Component.text("Page " + page.get(), NamedTextColor.GOLD)
);
```

> **Note:** Title updates force a packet-level inventory title change. Use sparingly.

## Requesting Manual Updates

In rare cases, you may need to trigger a re-render manually:

```java
context.requestUpdate();
```

This queues a new render cycle. It's rarely needed since state changes trigger re-renders automatically.

## View Dimensions

The render context exposes the inventory dimensions:

```java
int width = context.getViewWidth();    // columns (e.g., 9 for chest)
int height = context.getViewHeight();   // rows (e.g., 6 for 6-row chest)
```

For child components, these return the component's local dimensions, not the root inventory's.

## How State Changes Flow

```java
count.set(5)
  │
  ├─ State notifies its listener
  │
  ├─ Listener is the ViewReconciler
  │
  ├─ Reconciler checks if currently batching
  │    ├─ YES: defers the re-render until batch completes
  │    └─ NO: schedules an immediate re-render
  │
  └─ When re-render fires:
       ├─ New RenderContext is created (inherits existing state/ref/effect maps)
       ├─ view.render(newContext) is called
       ├─ Old vs new renderables are diffed → Patch
       ├─ Patch applied to inventory
       └─ Effects evaluated (cleanup old, run new)
```

## Effect Lifecycle

Effects (`useEffect`) are evaluated **after** the render and patch are applied:

1. **First render:** All effects run. No cleanup yet.
2. **Subsequent renders:** For each effect whose dependencies changed:
   - The previous effect's cleanup function runs
   - The new effect runs
3. **Unmount (view close):** All cleanup functions run.

Effects with `Collections.emptyList()` as dependencies only run on mount and clean up on unmount.

## Performance Tips

- **State changes are cheap** — The framework only updates changed slots
- **Use `Ref<T>` for non-visual data** — Avoids unnecessary re-renders
- **Use `useMemo` for expensive computations** — Prevents recalculation on every render
- **Use `useCallback` for stable handler references** — Useful when passing handlers to child components
- **Batch related state changes** — Multiple `set()` calls in auto-batched handlers are free; outside handlers, use `context.batch()`

## Next Steps

- **[State Management](State-Management)** — Auto-batching and state types
- **[Hooks](Hooks)** — Effects, memoization, and timers
- **[Debugging](Debugging)** — Render tracing and troubleshooting
