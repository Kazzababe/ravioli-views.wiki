# Accepting Player Items (VirtualContainerViewComponent)

The `VirtualContainerViewComponent` creates a region of editable slots that a player can freely place items into and take items from. It is essential for any GUI that requires player item input, such as crafting tables, shops, or anvils.

---

### Creation

Create an instance using the builder returned by `PaperComponents.virtual()`. It requires a `size(width, height)` and a `Ref` to hold its imperative handle.

```java
// Create a Ref to hold the handle. This is required.
final Ref<VirtualContainerViewComponent.Handle> containerHandle = context.useRef();

// Create a 2x2 virtual container instance.
final VirtualContainerViewComponent container = PaperComponents.virtual()
    .size(2, 2)
    .handle(containerHandle)
    .build();
```

Tip: You can pass the builder directly to the render context’s `set(...)` methods without calling `build()`; the context will build the component for you.

```java
// No build() needed — the context will build the component.
final Ref<VirtualContainerViewComponent.Handle> containerHandle = context.useRef();
context.set(0, 0, PaperComponents.virtual()
    .size(2, 2)
    .handle(containerHandle)
);
```

---

### Configuration

Configure the component fluently on the builder before calling `build()`.

- `.filter(Predicate<ItemStack>)`: Restricts which items a player can place in the container. If the predicate returns `false`, the placement is cancelled.
- `.onChange(Consumer<ChangeEvent>)`: Registers a callback that fires after a player successfully modifies a slot. It provides a `ChangeEvent` record with details about the interaction.
- `.initialItems(Map<Integer, ItemStack>)` or `.initialItems(Function<Integer, ItemStack>)`: Sets initial contents for slots.

To achieve immediate feedback, the library predicts the outcome of the `InventoryClickEvent` rather than waiting for the server to process it. While extensively tested, this predictive behavior could diverge from the final server state if another plugin modifies the event or if the underlying server mechanics change in a future update. For this reason, it's best used for updating a backing data model.

> Note: The `onChange` callback should be treated as a one-way data flow (from view to model). Modifying the inventory directly within this callback can disrupt the reconciliation process and lead to an inconsistent UI.

---

### Imperative Handle

The `VirtualContainer` is controlled externally via an **imperative handle**. This is a powerful "escape hatch" that allows a parent component to programmatically interact with the container's contents.

- **Access**: The handle is exposed through the `Ref` you provide via `.handle(...)`.
- **Methods**:
  - `handle.get(slot)` / `handle.get(x, y)`: Gets the `ItemStack` in a slot.
  - `handle.set(slot, itemStack)`: Sets the `ItemStack` in a slot (or null to clear).
- **⚠️ Timing**: The `Ref` will be empty on the first render pass. Any logic that uses the handle must check `handle.isPresent()`. The handle is guaranteed to be populated on all subsequent re-renders.

---

### ⚠️ Placement & Composition Rules

1. **Component Origin**: The coordinates you provide to `context.set(x, y, component)` define the origin (top-left corner) of the component within its parent grid.

2. **Slot Uniqueness**: A single slot in a parent's grid can only be the origin for one component. Placing two components at the same origin will overwrite the first.

```java
// ❌ INVALID: Both components originate from (1, 1).
context.set(1, 1, PaperComponents.virtual().size(1, 1).handle(handleA).build());
context.set(1, 1, PaperComponents.virtual().size(1, 1).handle(handleB).build()); // Overwrites the first container.

// Alternatively, using builders directly (no build()):
// context.set(1, 1, PaperComponents.virtual().size(1, 1).handle(handleA));
// context.set(1, 1, PaperComponents.virtual().size(1, 1).handle(handleB)); // Overwrites the first container.
```

---

### Complete Example

This example creates a 1x1 "Upgrade Station" slot that only accepts diamonds, uses the onChange callback to conditionally display an upgrade button, and uses the handle to process the upgrade.

```java
import dev.mckelle.gui.api.state.BooleanState;
import dev.mckelle.gui.api.state.Ref;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.container.VirtualContainerViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.Sound;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

// Inside a View's render method...

@Override
public void render(@NotNull final RenderContext<Void> context) {
    final Player player = context.getViewer();

    // State to track if a valid item is ready for upgrade.
    final BooleanState canUpgrade = context.useState(false);
    // Ref for the container's handle.
    final Ref<VirtualContainerViewComponent.Handle> upgradeSlotHandle = context.useRef();

    // Create and configure the virtual slot.
    final VirtualContainerViewComponent upgradeSlot = PaperComponents.virtual()
        .size(1, 1)
        .handle(upgradeSlotHandle)
        // Only allow diamonds to be placed.
        .filter(itemStack -> itemStack.getType() == Material.DIAMOND)
        // When the item changes, update our `canUpgrade` state.
        .onChange(changeEvent -> {
            final boolean hasItem = changeEvent.newItem() != null && changeEvent.newItem().getType() == Material.DIAMOND;
            canUpgrade.set(hasItem);
        })
        .build();

    // Place the virtual slot in the middle of the top row.
    context.set(4, 0, upgradeSlot);

    // Alternatively, pass the builder directly (no build() call needed):
    // context.set(4, 0, PaperComponents.virtual()
    //     .size(1, 1)
    //     .handle(upgradeSlotHandle)
    //     .filter(itemStack -> itemStack.getType() == Material.DIAMOND)
    //     .onChange(changeEvent -> {
    //         final boolean hasItem = changeEvent.newItem() != null && changeEvent.newItem().getType() == Material.DIAMOND;
    //         canUpgrade.set(hasItem);
    //     })
    // );

    // Conditionally render the confirmation button.
    if (canUpgrade.get()) {
        context.set(
            4,
            2,
            PaperComponents.item(() -> {
                final ItemStack itemStack = new ItemStack(Material.ANVIL);
                itemStack.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Click to Upgrade")));
                return itemStack;
            }),
            clickContext -> {
                if (upgradeSlotHandle.isPresent()) {
                    final VirtualContainerViewComponent.Handle handle = upgradeSlotHandle.get();

                    // Give the reward and clear the slot.
                    player.getInventory().addItem(new ItemStack(Material.NETHERITE_INGOT));
                    handle.set(0, null);
                    player.playSound(player.getLocation(), Sound.BLOCK_ANVIL_USE, 1.0f, 1.0f);
                }
            }
        );
    } else {
        context.set(
            4,
            2,
            PaperComponents.item(() -> {
                final ItemStack itemStack = new ItemStack(Material.LIGHT_GRAY_STAINED_GLASS_PANE);
                itemStack.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Place a Diamond to Upgrade")));
                return itemStack;
            })
        );
    }
}
```
```