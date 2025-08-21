# Displaying Dynamic Lists (PaginatedContainerViewComponent)

The `PaginatedContainerViewComponent` is designed to display large collections of items by breaking them down into navigable pages. It is the ideal solution for server shops, player vaults, leaderboards, or any menu that needs to display a dynamic list of data.

---

### Creation

Use the builder returned by `PaperComponents.paginated()`.

Rectangular size:
```java
// A Ref to hold the handle is required.
final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();

final PaginatedContainerViewComponent<Player> playerList = PaperComponents.<Player>paginated()
    .size(7, 2)                      // Width, Height
    .loader((page, pageSize, callback) -> {
        final int from = page * pageSize;
        final int to = Math.min(from + pageSize, onlinePlayers.size());
        callback.accept(onlinePlayers.subList(from, to), onlinePlayers.size()); // totalItems
    })
    .renderer((player, index) -> PaperComponents.item(() -> {
        final ItemStack itemStack = new ItemStack(Material.PLAYER_HEAD);
        itemStack.editMeta(SkullMeta.class, meta -> {
            meta.setOwningPlayer(player);
            meta.displayName(Component.text(player.getName()));
        });
        return itemStack;
    }))
    .handle(handle)
    .build();
```

Mask-driven size:
```java
final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();

final PaginatedContainerViewComponent<Player> playerListAlt = PaperComponents.<Player>paginated()
    .mask("#######", "#######")      // 7x2 mask
    .loader((page, pageSize, callback) -> {
        final int from = page * pageSize;
        final int to = Math.min(from + pageSize, onlinePlayers.size());
        callback.accept(onlinePlayers.subList(from, to), onlinePlayers.size());
    })
    .renderer((player, index) -> PaperComponents.item(/* ... */))
    .handle(handle)
    .build();
```

Tip: You can pass the builder directly to the render context’s `set(...)` methods without calling `build()`; the context will build the component for you.

```java
final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();
context.set(1, 1, PaperComponents.<Player>paginated()
    .size(7, 2)
    .loader((page, pageSize, callback) -> {
        final int from = page * pageSize;
        final int to = Math.min(from + pageSize, onlinePlayers.size());
        callback.accept(onlinePlayers.subList(from, to), onlinePlayers.size());
    })
    .renderer((player, index) -> PaperComponents.item(/* ... */))
    .handle(handle)
);
```

---

### Configuration

The component’s behavior is defined by functions you configure on the builder:

- **loader (DataLoader<T>)**: Core data-fetching logic.
  - Signature: `void load(int page, int pageSize, BiConsumer<List<T>, Integer> callback)`
  - **page**: 0-based page index to load
  - **pageSize**: maximum number of items per page (derived from the mask or width×height)
  - Must invoke `callback.accept(itemsForPage, totalItems)`:
    - **itemsForPage**: list of size 0..pageSize for the requested page
    - **totalItems**: total number of items across the entire dataset (not total pages)
  - May be synchronous or asynchronous

- **cellRenderer (CellRenderer<Player, T>)**: Visual representation of a single item.
  - Receives an item `T` from the loader’s `itemsForPage`
  - Returns a `ViewRenderable` (e.g., created with `PaperComponents.item()`)

- **click mapping (optional)**:
  - `.map(BiConsumer<T, ClickContext>)` simple per-item click
  - `.map(Function<T, Runnable>)` per-item runnable action
  - `.mapIndexed(BiFunction<T, Integer, ClickHandler<Player, ClickContext>>)` index-aware handler
  - `.mapIndexed(BiFunction<T, Integer, Runnable>)` index-aware runnable

Example:
```java
final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();

final var listWithClicks = PaperComponents.<Player>paginated()
    .size(7, 2)
    .loader((page, pageSize, callback) -> { /* ... */ })
    .renderer((player, index) -> /* ... */)
    .map((player, clickContext) -> clickContext.getViewer().sendMessage(Component.text(player.getName())))
    .handle(handle)
    .build();
```

---

### Imperative Handle

The `PaginatedContainer` is controlled externally via an **imperative handle**. This allows a parent component to command the container to change its state.

- **Access**: The handle is exposed through the `Ref` you provide during creation.
- **Methods**:
  - `handle.next()`: Moves to the next page.
  - `handle.previous()`: Moves to the previous page.
  - `handle.gotoPage(int)`: Jumps to a specific page.
  - `handle.currentPage()`: Returns the current page index.
  - `handle.totalPages()`: Returns the total number of pages.
- **⚠️ Timing**: The `Ref` will be empty on the first render pass. Any logic that uses the handle must check `handle.isPresent()`.

---

### ⚠️ Placement & Composition Rules

1. **Component Origin**: The coordinates you provide to `context.set(x, y, component)` define the origin (top-left corner) of that component within its parent grid.

2. **Slot Uniqueness**: A single slot in a parent's grid can only be the origin for one component. Placing two components at the same origin will overwrite the first.

---

### Complete Example

```java
import dev.mckelle.gui.api.state.Ref;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.container.PaginatedContainerViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Bukkit;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.meta.SkullMeta;
import org.jetbrains.annotations.NotNull;

import java.util.ArrayList;
import java.util.List;

@Override
public void render(@NotNull final RenderContext<Void> context) {
    final List<Player> onlinePlayers = new ArrayList<>(Bukkit.getOnlinePlayers());
    final Ref<PaginatedContainerViewComponent.Handle> paginationHandle = context.useRef();

    final PaginatedContainerViewComponent<Player> playerList = PaperComponents.<Player>paginated()
        .size(7, 2)
        .loader((page, pageSize, callback) -> {
            final int from = page * pageSize;
            final int to = Math.min(from + pageSize, onlinePlayers.size());
            callback.accept(onlinePlayers.subList(from, to), onlinePlayers.size());
        })
        .renderer((player, index) -> PaperComponents.item(() -> {
            final ItemStack head = new ItemStack(Material.PLAYER_HEAD);
            head.editMeta(SkullMeta.class, meta -> {
                meta.setOwningPlayer(player);
                meta.displayName(Component.text(player.getName()));
            });
            return head;
        }))
        .handle(paginationHandle)
        .build();

    context.set(1, 1, playerList);

    final PaginatedContainerViewComponent.Handle handle = paginationHandle.get();
    if (handle != null) {
        if (handle.currentPage() > 0) {
            context.set(3, 4, PaperComponents.item(() -> new ItemStack(Material.ARROW)), () -> handle.previous());
        }
        if (handle.currentPage() < handle.totalPages() - 1) {
            context.set(5, 4, PaperComponents.item(() -> new ItemStack(Material.ARROW)), () -> handle.next());
        }
    }

    // Alternatively, pass the builder directly (no build() call needed):
    // context.set(1, 1, PaperComponents.<Player>paginated()
    //     .size(7, 2)
    //     .loader((page, pageSize, callback) -> {
    //         final int from = page * pageSize;
    //         final int to = Math.min(from + pageSize, onlinePlayers.size());
    //         callback.accept(onlinePlayers.subList(from, to), onlinePlayers.size());
    //     })
    //     .renderer((player, index) -> PaperComponents.item(/* ... */))
    //     .handle(paginationHandle)
    // );
}
```
```