# VirtualContainerViewComponent

The `VirtualContainerViewComponent` creates **player-editable slots** within a GUI — regions where players can freely place, pick up, swap, and drag items, just like a real chest. You get full programmatic control via a `Handle`, plus callbacks for every change.

## Basic Usage

```java
import dev.mckelle.gui.api.state.Ref;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.container.VirtualContainerViewComponent;

final Ref<VirtualContainerViewComponent.Handle> handle = context.useRef();

context.set(0, 0, PaperComponents.virtual()
    .size(9, 1)
    .handle(handle)
    .build()
);

// Later, read what the player placed:
final ItemStack firstSlot = handle.get().get(0);
```

## Builder API

Access the builder via `PaperComponents.virtual()`.

### Required Configuration

| Method | Description |
|---|---|
| `.size(width, height)` | Dimensions of the editable region in slots |

### Optional Configuration

| Method | Description |
|---|---|
| `.handle(Ref<Handle>)` | Ref that receives the imperative handle |
| `.filter(Predicate<ItemStack>)` | Only allow items matching this predicate from being placed within |
| `.onChange(Consumer<ChangeEvent>)` | Callback for each individual slot change |
| `.onBatchChange(Consumer<BatchChangeEvent>)` | Callback for batch changes (drag, shift-click) |
| `.initialItems(Map<Integer, ItemStack>)` | Pre-fill slots by index |
| `.initialItems(Function<Integer, ItemStack>)` | Pre-fill slots with a supplier function |
| `.bind(VirtualContainerDataBinding)` | Two-way data binding (see [Data Binding](Data-Binding)) |
| `.key(String)` | Stable component identity |

## Handle API

The `Handle` lets you read and write container contents programmatically.

| Method | Description |
|---|---|
| `get(int slot)` | Get item at local slot index |
| `get(int x, int y)` | Get item at local coordinates |
| `set(int slot, ItemStack)` | Set item at local slot (null to clear) |
| `set(int x, int y, ItemStack)` | Set item at local coordinates |
| `size()` | Total number of slots (width × height) |
| `items()` | Unmodifiable list of all items |
| `stream()` | Stream over all items |
| `toLocalSlot(int rootSlot)` | Convert root inventory slot to local (-1 if outside) |
| `getWidth()` | Container width |
| `getHeight()` | Container height |

### ItemContainer Convenience Methods

Both `Handle` and `SnapshotHandle` implement the `ItemContainer` interface, which provides:

| Method | Description |
|---|---|
| `first()` | `Optional<ItemStack>` for slot 0 |
| `firstNonEmpty()` | `Optional<ItemStack>` for slot 0, excluding air |
| `hasItems()` | `true` if any slot is non-empty |
| `isEmpty()` | `true` if all slots are empty |
| `countItems()` | Number of non-empty slots |
| `countEmpty()` | Number of empty slots |
| `nonEmpty()` | Stream of only non-empty items |

## Item Filters

Restrict what players can place into the container:

```java
// Only allow diamonds
.filter((stack) -> stack.getType() == Material.DIAMOND)

// Only allow items with a specific lore tag
.filter((stack) -> {
    if (!stack.hasItemMeta()) {
        return false;
    }
    final List<Component> lore = stack.getItemMeta().lore();

    return lore != null && lore.stream().anyMatch((line) ->
        PlainTextComponentSerializer.plainText().serialize(line).contains("[Tradeable]")
    );
})
```

## Change Callbacks

### onChange — Per-Slot Changes

Fires for each individual slot modification:

```java
.onChange((event) -> {
    final Player player = event.player();
    final int slot = event.slot();
    final ItemStack oldItem = event.oldItem();  // null if was empty
    final ItemStack newItem = event.newItem();  // null if now empty

    player.sendMessage("Slot " + slot + " changed!");

    // Cancel this specific change
    event.cancel();
})
```

**`ChangeEvent` methods:**

| Method | Description |
|---|---|
| `player()` | The player who made the change |
| `slot()` | The root inventory slot index |
| `oldItem()` | Item before the change (null if empty) |
| `newItem()` | Item after the change (null if empty) |
| `snapshot()` | `InventorySnapshot` of predicted post-change state |
| `handle()` | `SnapshotHandle` for reading/writing within the snapshot |
| `cancel()` | Cancel this individual change |
| `isCancelled()` | Check if cancelled |
| `createSnapshotHandle(Ref<Handle>)` | Get a snapshot handle for another container |
| `createSnapshotHandle(Handle)` | Get a snapshot handle for another container |

### onBatchChange — Multi-Slot Changes

Fires after all individual changes in a batch (drag, shift-click) have been processed:

```java
.onBatchChange(event -> {
    final List<VirtualContainerViewComponent.ChangeEvent> changes = event.changes();

    for (var change : changes) {
        // Process each change
    }
    // Cancel ALL changes in the batch
    event.cancel();
})
```

**`BatchChangeEvent` methods:**

| Method | Description |
|---|---|
| `player()` | The player who made the changes |
| `changes()` | Unmodifiable list of all `ChangeEvent`s in the batch |
| `snapshot()` | `InventorySnapshot` of predicted post-change state |
| `handle()` | `SnapshotHandle` for the container |
| `cancel()` | Cancel the entire batch |
| `isCancelled()` | Check if cancelled |
| `createSnapshotHandle(Ref<Handle>)` | Get a snapshot handle for another container |
| `createSnapshotHandle(Handle)` | Get a snapshot handle for another container |

> **Note:** Calling `cancel()` on a `ChangeEvent` within a batch has no effect. Use `BatchChangeEvent.cancel()` to cancel the entire batch.

## SnapshotHandle

During `onChange` and `onBatchChange` callbacks, you receive a `SnapshotHandle` instead of a direct `Handle`. This reads from a **predicted snapshot** of the inventory state, ensuring consistency:

```java
.onChange((event) -> {
    // Read from the snapshot — sees the predicted post-change state
    final SnapshotHandle handle = event.handle();
    final ItemStack item = handle.get(0);

    // Modify the snapshot — changes applied when reconciled
    handle.set(1, new ItemStack(Material.DIAMOND));
})
```

### Cross-Container Snapshots

In views with **multiple virtual containers**, use `createSnapshotHandle()` to read other containers within the same consistent snapshot:

```java
final Ref<VirtualContainerViewComponent.Handle> ingredientsHandle = context.useRef();
final Ref<VirtualContainerViewComponent.Handle> outputHandle = context.useRef();

// On the ingredients container:
.onChange((event) -> {
    final SnapshotHandle ingredients = event.handle();
    final SnapshotHandle output = event.createSnapshotHandle(outputHandle);

    // Both read from the same consistent snapshot
    final ItemStack ingredient = ingredients.get(0);
    final ItemStack currentOutput = output.get(0);

    // Compute new output based on ingredients
    final ItemStack result = computeResult(ingredients);

    output.set(0, result);
})
```

## Initial Items

Pre-fill slots when the container first renders:

```java
// By slot map
.initialItems(Map.of(
    0, new ItemStack(Material.DIAMOND),
    4, new ItemStack(Material.EMERALD)
))

// By supplier function
.initialItems((slot) -> {
    if (slot < savedItems.size()) {
        return savedItems.get(slot);
    }
    return null;
})
```

## Complete Example: Crafting Input with Validation

```java
public final class CraftingView extends ProplessView {

    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.size(3);
        context.title("Crafting Station");
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final Ref<VirtualContainerViewComponent.Handle> ingredientHandle = context.useRef();
        final BooleanState canCraft = context.useState(false);

        // Border
        context.set(0, PaperComponents.layout()
            .mask(
                "XXXXXXXXX",
                "X     XRX",
                "XXXXXXXXX"
            )
            .map('X', PaperComponents.item(borderStack()))
            .map('R', PaperComponents.item(resultItem(canCraft.get())), () -> {
                if (!canCraft.get()) {
                    return;
                }
                performCraft(context.getViewer(), ingredientHandle.get());
            })
            .build()
        );

        // 5 editable ingredient slots
        context.set(1, 1, PaperComponents.virtual()
            .size(5, 1)
            .handle(ingredientHandle)
            .filter((stack) -> isValidIngredient(stack))
            .onBatchChange((event) -> {
                final boolean valid = checkRecipe(event.handle());

                canCraft.set(valid);
            })
            .build()
        );
    }

    private boolean isValidIngredient(@NotNull final ItemStack stack) {
        return stack.getType() != Material.BEDROCK;
    }

    private boolean checkRecipe(@NotNull final VirtualContainerViewComponent.SnapshotHandle handle) {
        return handle.countItems() >= 3;
    }

    private void performCraft(@NotNull final Player player, @NotNull final VirtualContainerViewComponent.Handle handle) {
        for (int i = 0; i < handle.size(); i++) {
            handle.set(i, null);
        }
        player.sendMessage("Crafted!");
    }

    private @NotNull ItemStack borderStack() {
        final ItemStack stack = new ItemStack(Material.GRAY_STAINED_GLASS_PANE);

        stack.editMeta((itemMeta) -> itemMeta.displayName(Component.empty()));

        return stack;
    }

    private @NotNull ItemStack resultItem(final boolean canCraft) {
        final Material type = canCraft ? Material.LIME_DYE : Material.GRAY_DYE;
        final ItemStack stack = new ItemStack(type);

        stack.editMeta((itemMeta) -> itemMeta.displayName(
            Component.text(canCraft ? "Click to craft!" : "Add ingredients...",
                canCraft ? NamedTextColor.GREEN : NamedTextColor.GRAY)
        ));
        return stack;
    }
}
```

## Next Steps

- **[Data Binding](Data-Binding)** — Two-way sync between virtual containers and data sources
- **[LayoutContainerViewComponent](LayoutContainerViewComponent)** — Mask-driven grid layouts
- **[PaginatedContainerViewComponent](PaginatedContainerViewComponent)** — Paginated data lists
