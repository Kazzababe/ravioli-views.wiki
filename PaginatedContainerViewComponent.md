# PaginatedContainerViewComponent

The `PaginatedContainerViewComponent` displays large collections of data across multiple pages. It manages page state, data loading (sync or async), per-cell rendering, click handling, and exposes an imperative `Handle` for navigation.

## Basic Usage

```java
import dev.mckelle.gui.api.state.Ref;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.container.PaginatedContainerViewComponent;

final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();

context.set(0, PaperComponents.<String>paginated()
    .loader((page, pageSize, callback) -> {
        final List<String> items = getItemsForPage(page, pageSize);
        final int totalItems = getTotalItemCount();

        callback.accept(items, totalItems);
    })
    .renderer((item, index) -> PaperComponents.item(buildItemStack(item)))
    .handle(handle)
    .size(9, 3)
    .build()
);
```

## Builder API

Access the builder via `PaperComponents.<T>paginated()` where `T` is the type of your data items.

### Required Configuration

| Method | Description |
|---|---|
| `.loader(DataLoader)` | Provides data for each page |
| `.renderer(CellRenderer)` | Converts each data item to a `ViewRenderable` |
| `.handle(Ref<Handle>)` | Ref that receives the imperative handle |
| `.size(width, height)` or `.mask(String...)` | Defines the slot layout |

### Optional Configuration

| Method | Description |
|---|---|
| `.clickMapper(CellClick)` | Per-item click handler factory |
| `.map(...)` | Simplified click mapping (multiple overloads) |
| `.loaderExecutor(Executor)` | Run the data loader on a custom executor |
| `.renderExecutor(Executor)` | Run cell rendering on a custom executor |
| `.refreshBehavior(RefreshBehavior)` | What to show during page loads |
| `.useSuspendedRenderables(boolean)` | Enable/disable smooth transitions (default: `true`) |
| `.key(String)` | Stable component identity |
| `.component(char, component)` | Map mask characters to decoration components |

## Data Loading

### Synchronous Loader

The `DataLoader` receives `(page, pageSize, callback)`. Call the callback with the items for that page and the total item count:

```java
.loader((page, pageSize, callback) -> {
    final int startIndex = page * pageSize;
    final int endIndex = Math.min(startIndex + pageSize, allItems.size());
    final List<MyItem> pageItems = allItems.subList(startIndex, endIndex);

    callback.accept(pageItems, allItems.size());
})
```

### Convenience: syncFromList

If you have all items in memory, use the shorthand:

```java
.syncFromList(allItems)
```

### Asynchronous Loader

For database queries or API calls, use `.async()` with a `CompletableFuture`:

```java
.async((page, pageSize) ->
    CompletableFuture.supplyAsync(() -> {
        final List<MyItem> items = database.query(page, pageSize);
        final int total = database.count();

        return new AsyncDataLoader.LoadResult<>(items, total);
    })
)
```

### Custom Executor

Run the loader on a specific thread pool:

```java
.loader(myLoader)
.loaderExecutor(Bukkit.getScheduler().getMainThreadExecutor(plugin))
```

## Cell Rendering

The `CellRenderer` converts each data item into a `ViewRenderable`:

```java
.renderer((item, index) -> {
    final ItemStack stack = new ItemStack(item.material());
    
    stack.editMeta((itemMeta) -> {
        itemMeta.displayName(Component.text(item.name()));
        itemMeta.lore(List.of(
            Component.text("Price: " + item.price() + "g", NamedTextColor.GOLD)
        ));
    });
    return PaperComponents.item(stack);
})
```

## Click Handling

### Simple Click Mapping

```java
// (item, clickContext) -> void
.map((item, click) -> {
    click.getViewer().sendMessage("You clicked: " + item.name());
})
```

### Index-Aware Click Mapping

```java
// (item, index) -> ClickHandler
.map((item, index) -> (click) -> {
    click.getViewer().sendMessage("Item #" + index + ": " + item.name());
})
```

### Runnable-Based Click Mapping

```java
// item -> Runnable
.map((item) -> () -> {
    purchaseItem(item);
})
```

### Full CellClick Interface

```java
.clickMapper((item, index) -> (clickContext) -> {
    if (clickContext.getClickType() == ClickType.LEFT) {
        buyItem(item);
    } else if (clickContext.getClickType() == ClickType.RIGHT) {
        previewItem(item);
    }
})
```

## Layout

### Rectangular Layout

Every slot is used for paginated items:

```java
.size(9, 3)  // 27 items per page
```

### Mask-Based Layout

Use a character mask for custom shapes. The `#` character (or any non-space character not mapped to a component) is used for item slots:

```java
.mask(
    " ####### ",
    " ####### ",
    " ####### "
)
// 21 items per page (7×3), with empty columns on the sides
```

### Mask with Decoration

Map additional characters to static items or components alongside the paginated content:

```java
.mask(
    "XXXXXXXXX",
    " ####### ",
    " ####### ",
    "P       N"
)
.component('X', PaperComponents.layout()
    .mask("XXXXXXXXX")
    .map('X', PaperComponents.item(borderStack))
    .build()
)
// 'P' and 'N' can be handled separately outside the paginated component
```

## Handle API

The `Handle` is an imperative API for controlling pagination from outside the component. Access it via the `Ref<Handle>` you passed to the builder:

```java
final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();

// ... build and set the paginated component ...

// Navigation buttons
context.set(0, 5, PaperComponents.item(prevArrow), (click) -> {
    handle.get().previous();
});
context.set(8, 5, PaperComponents.item(nextArrow), (click) -> {
    handle.get().next();
});
```

| Method | Description |
|---|---|
| `next()` | Go to the next page (no-op if already on last) |
| `previous()` | Go to the previous page (no-op if already on first) |
| `gotoPage(int page)` | Jump to a specific page (0-indexed) |
| `currentPage()` | Get the current page number (0-indexed) |
| `totalPages()` | Get the total number of pages |
| `refresh()` | Reload the current page's data |
| `hasPrevious()` | Get whether there is a previous page |
| `hasNext()` | Get whether there is a next page |

## Refresh Behavior

Controls what happens to existing items while a new page is loading:

| Value | Behavior |
|---|---|
| `RefreshBehavior.KEEP` | Keep old items visible until new data arrives (default) |
| `RefreshBehavior.CLEAR` | Clear slots immediately while loading |

```java
.refreshBehavior(PaginatedContainerViewComponent.RefreshBehavior.CLEAR)
```

## Suspended Renderables

By default, each cell is rendered through a `SuspendedRenderable` wrapper that keeps the previous content visible until the new content is ready. This prevents flickering during page transitions.

Disable it if cell rendering is always synchronous and you want to minimize follow-up renders:

```java
.useSuspendedRenderables(false)
```

## Complete Example

```java
public final class LeaderboardView extends ProplessView {

    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.size(6);
        context.title("Leaderboard");
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();
        final ItemStack border = new ItemStack(Material.BLACK_STAINED_GLASS_PANE);

        border.editMeta((itemMeta) -> itemMeta.displayName(Component.empty()));

        final ItemStack prevArrow = new ItemStack(Material.ARROW);

        prevArrow.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Previous Page")));

        final ItemStack nextArrow = new ItemStack(Material.ARROW);

        nextArrow.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Next Page")));

        // Border layout
        context.set(0, PaperComponents.layout()
            .mask(
                "XXXXXXXXX",
                "X       X",
                "X       X",
                "X       X",
                "X       X",
                "XXXP NXXX"
            )
            .map('X', PaperComponents.item(border))
            .map('P', PaperComponents.item(prevArrow), () -> handle.get().previous())
            .map('N', PaperComponents.item(nextArrow), () -> handle.get().next())
            .build()
        );

        // Paginated content inside the border
        context.set(1, 1, PaperComponents.<LeaderboardEntry>paginated()
            .async((page, pageSize) ->
                CompletableFuture.supplyAsync(() -> {
                    final List<LeaderboardEntry> entries = database.getLeaderboard(page, pageSize);
                    final int total = database.getLeaderboardSize();

                    return new PaginatedContainerViewComponent.AsyncDataLoader.LoadResult<>(entries, total);
                })
            )
            .renderer((entry, index) -> {
                final ItemStack head = new ItemStack(Material.PLAYER_HEAD);
                
                head.editMeta((itemMeta) -> {
                    itemMeta.displayName(Component.text(entry.name(), NamedTextColor.GOLD));
                    itemMeta.lore(List.of(
                        Component.text("Score: " + entry.score(), NamedTextColor.GRAY)
                    ));
                });
                return PaperComponents.item(head);
            })
            .map((entry, click) -> {
                click.getViewer().sendMessage(
                    Component.text("Viewing " + entry.name() + "'s profile...")
                );
            })
            .handle(handle)
            .size(7, 4)
            .build()
        );
    }
}
```

## Next Steps

- **[LayoutContainerViewComponent](LayoutContainerViewComponent)** — Mask-driven grid layouts
- **[VirtualContainerViewComponent](VirtualContainerViewComponent)** — Player-editable item slots
- **[Components](Components)** — Building your own custom components
