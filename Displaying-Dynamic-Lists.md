# Displaying Dynamic Lists (PaginatedContainerViewComponent)

The `PaginatedContainerViewComponent` is designed to display large collections of items by breaking them down into navigable pages. It is the ideal solution for server shops, player vaults, leaderboards, or any menu that needs to display a dynamic list of data.

---

### Creation

You create an instance using the `PaperComponents.paginatedContainer` factory method. It requires the container's dimensions, a `loader` function, a `cellRenderer` function, and a `Ref` for its imperative handle.

```java
// A Ref to hold the handle is required.
final Ref<PaginatedContainerViewComponent.Handle> handle = context.useRef();

// Create the component instance.
final PaginatedContainerViewComponent<Player> playerList = PaperComponents.paginatedContainer(
    7, 2,   // Width and Height
    loader, // The function to fetch data for a page
    renderer, // The function to render a single item
    handle  // The ref to expose the handle
);
```

---

### Configuration

The component's behavior is defined by two key functions passed during its creation:

-   **`loader` (BiConsumer<Integer, BiConsumer<List<T>, Integer>>)**: This is the core logic for data fetching.
    -   It receives the `page` index (0-based) that needs to be displayed.
    -   It must eventually call the `callback` with two arguments: the `List<T>` of items for that page, and the `Integer` total number of items.
    -   This function is designed to work both synchronously and asynchronously.

-   **`cellRenderer` (CellRenderer<Player, T>)**: This function is responsible for the visual representation of a single item.
    -   It receives an object `T` from the list provided by the loader.
    -   It must return a `ViewRenderable` (e.g., an item created with `PaperComponents.item()`).

---

### Imperative Handle

The `PaginatedContainer` is controlled externally via an **imperative handle**. This allows a parent component to command the container to change its state.

-   **Access**: The handle is exposed through the `Ref` you provide during creation.
-   **Methods**:
    -   `handle.next()`: Moves to the next page.
    -   `handle.previous()`: Moves to the previous page.
    -   `handle.gotoPage(int)`: Jumps to a specific page.
    -   `handle.currentPage()`: Returns the current page index.
    -   `handle.totalPages()`: Returns the total number of pages.
-   **⚠️ Timing**: The `Ref` will be empty on the first render pass. Any logic that uses the handle **must** check `handle.isPresent()` to avoid a `NullPointerException`.

---

### ⚠️ Placement & Composition Rules

1.  **Component Origin**: The coordinates you provide to `context.set(x, y, component)` define the **origin** (the top-left corner) of that component within its parent's grid.

2.  **Slot Uniqueness**: A single slot in a parent's grid can only be the origin for **one** component. Placing two components at the same origin will result in the second one overwriting the first.

---

### Complete Example

This example displays a paginated list of all online players, with "Back" and "Next" buttons that appear conditionally and correctly trigger parent updates.

```java
import dev.mckelle.gui.api.state.Ref;
import dev.mckelle.gui.core.component.PaginatedContainerViewComponent;
import dev.mckelle.gui.paper.PaperComponents;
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

// Inside a View's render method...
@Override
public void render(@NotNull final RenderContext<Void> context) {
    final Ref<PaginatedContainerViewComponent.Handle> paginationHandle = context.useRef();
    final List<Player> onlinePlayers = new ArrayList<>(Bukkit.getOnlinePlayers());

    // 1. Create and configure the component instance
    final PaginatedContainerViewComponent<Player> playerList = PaperComponents.paginatedContainer(
        7, // Width
        2, // Height
        // Loader:
        (page, callback) -> {
            final int from = page * pageSize;
            final int to = Math.min(from + pageSize, onlinePlayers.size());

            callback.accept(onlinePlayers.subList(from, to), onlinePlayers.size());
        },
        // Cell Renderer:
        (player, index) -> PaperComponents.item(() -> {
            final ItemStack itemStack = new ItemStack(Material.PLAYER_HEAD);

            itemStack.editMeta(SkullMeta.class, (itemMeta) -> {
                itemMeta.setOwningPlayer(player);
                itemMeta.displayName(Component.text(player.getName()));
            });

            return itemStack;
        }),
        paginationHandle
    );

    // 2. Place the component in the view
    context.set(1, 1, playerList);

    // 3. Add navigation controls using the handle
    final PaginatedContainerViewComponent.Handle handle = paginationHandle.get();

    if (handle != null) {
        // Previous Page Button
        if (handle.currentPage() > 0) {
            context.set(3, 4, PaperComponents.item(() -> new ItemStack(Material.ARROW)), (click) -> {
                handle.previous();
            });
        }
        // Next Page Button
        if (handle.currentPage() < handle.totalPages() - 1) {
            context.set(5, 4, PaperComponents.item(() -> new ItemStack(Material.ARROW)), (click) -> {
                handle.next();
            });
        }
    }
}
```