# Accepting Player Items (VirtualContainerViewComponent)

The `VirtualContainerViewComponent` creates a region of editable slots that a player can freely place items into and take items from. It is essential for any GUI that requires player item input, such as crafting tables, shops, or anvils.

---

### Creation

You create an instance using the `PaperComponents.virtualContainer` factory method. It requires a `width`, `height`, and a `Ref` to hold its imperative handle.

```java
// Create a Ref to hold the handle. This is required.
final Ref<VirtualContainerViewComponent.Handle> containerHandle = context.useRef();

// Create a 2x2 virtual container instance.
final VirtualContainerViewComponent container = PaperComponents.virtualContainer(2, 2, containerHandle);
```

---

### Configuration

The component is configured by chaining methods onto the instance before placing it.

-   `.filter(Predicate<ItemStack>)`: Restricts which items a player is allowed to place in the container's slots. If the predicate returns `false`, the placement is cancelled.
-   `.onChange(Consumer<ChangeEvent>)`: Registers a callback that fires *after* a player successfully modifies a slot. It provides a `ChangeEvent` record with details about the interaction.

    To achieve this immediate feedback, the library predicts the outcome of the `InventoryClickEvent` rather than waiting for the server to process it. While extensively tested, this predictive behavior could diverge from the final server state if another plugin modifies the event or if the underlying server mechanics change in a future update. For this reason, it's best used for updating a backing data model.

    > **Note**: The `onChange` callback should be treated as a one-way data flow (from view to model). Modifying the inventory directly within this callback can disrupt the reconciliation process and lead to an inconsistent UI.

---

### Imperative Handle

The `VirtualContainer` is controlled externally via an **imperative handle**. This is a powerful "escape hatch" that allows a parent component to programmatically interact with the container's contents.

-   **Access**: The handle is exposed through the `Ref` you provide during creation.
-   **Methods**:
    -   `handle.get(slot)`: Gets the `ItemStack` in a specific slot.
    -   `handle.set(slot, itemStack)`: Sets the `ItemStack` in a specific slot.
-   **⚠️ Timing**: The `Ref` will be empty on the first render pass. Any logic that uses the handle **must** check `handle.isPresent()` to avoid a `NullPointerException`. The handle is guaranteed to be populated on all subsequent re-renders.

---

### ⚠️ Placement & Composition Rules

Understanding how to place a `VirtualContainerViewComponent` is essential for using it correctly.

1.  **Component Origin**: The coordinates you provide to `context.set(x, y, component)` define the **origin** (the top-left corner) of that component within its parent's grid.

2.  **Slot Uniqueness**: A single slot in a parent's grid can only be the origin for **one** component. Placing two components at the same origin will result in the second one overwriting the first.

    ```java
    // ❌ INVALID: Both components are trying to originate from the same slot (1, 1).
    context.set(1, 1, PaperComponents.virtualContainer(1, 1, handleA));
    context.set(1, 1, PaperComponents.virtualContainer(1, 1, handleB)); // This overwrites the first container.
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
    final VirtualContainerViewComponent upgradeSlot = PaperComponents.virtualContainer(1, 1, upgradeSlotHandle)
        // Only allow diamonds to be placed.
        .filter(itemStack -> itemStack.getType() == Material.DIAMOND)
        // When the item changes, update our `canUpgrade` state.
        .onChange(changeEvent -> {
            final boolean hasItem = changeEvent.newItem() != null && changeEvent.newItem().getType() == Material.DIAMOND;
            
            canUpgrade.set(hasItem);
        });

    // Place the virtual slot in the middle of the top row.
    context.set(4, 0, upgradeSlot);

    // Conditionally render the confirmation button.
    if (canUpgrade.get()) {
        context.set(
            4, 
            2, 
            PaperComponents.item(() -> {
                final ItemStack itemStack = new ItemStack(Material.ANVIL);

                itemStack.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Click to Upgrade")));

                return itemStack;
            }), (clickContext) -> {
            // Check if the handle is ready.
            if (upgradeSlotHandle.isPresent()) {
                final VirtualContainerViewComponent.Handle handle = upgradeSlotHandle.get();

                // Give the reward and clear the slot.
                player.getInventory().addItem(new ItemStack(Material.NETHERITE_INGOT));
                handle.set(0, null);
            }
        });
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