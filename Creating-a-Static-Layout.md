# LayoutContainerViewComponent

The `LayoutContainerViewComponent` is a powerful component for creating GUIs with a fixed, decorative structure. It allows you to design complex layouts declaratively using a character-based mask, making it ideal for borders, dividers, and static menus.

---

### Creation

Use the builder returned by `PaperComponents.layout()`.

The dimensions of the component are determined by the string array you pass to `.mask(...)`. Each string represents a row, and the length of the strings determines the width. All rows must have the same length.

```java
// This creates a 9x3 component.
final LayoutContainerViewComponent layout = PaperComponents.layout()
    .mask(
        "GGGGGGGGG",
        "G       G",
        "GGGGXGGGG"
    )
    .build();
```

Tip: You can pass the builder directly to the render context’s `set(...)` methods without calling `build()`; the context will build the component for you.

```java
// No build() needed — the context will build the component.
context.set(0, 1, PaperComponents.layout()
    .mask(
        "GGGGGGGGG",
        "G       G",
        "GGGGXGGGG"
    )
    .map('G', PaperComponents.item(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)))
    .map('X', PaperComponents.item(new ItemStack(Material.BARRIER)), () -> viewer.closeInventory())
);
```

---

### Configuration

Configure the component by chaining builder `.map(...)` calls to associate characters with items and optional click handlers. Space characters (' ') are ignored automatically.

Static mappings:
- `.map(char, ViewRenderable)`: Renders the same item for every occurrence of the character.
- `.map(char, ViewRenderable, Runnable)`: Renders an item with a simple click action.
- `.map(char, ViewRenderable, Consumer<ClickContext>)`: Renders an item with a click handler that receives the click context.

```java
// Static items; simple close on 'X'
final LayoutContainerViewComponent layout = PaperComponents.layout()
    .mask(
        "GGGGGGGGG",
        "G       G",
        "GGGGXGGGG"
    )
    .map('G', PaperComponents.item(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)))
    .map('X', PaperComponents.item(new ItemStack(Material.BARRIER)), () -> viewer.closeInventory())
    .build();
```

Dynamic (index-based) mappings:
- `.map(char, IntFunction<ViewRenderable>)`
- `.map(char, IntFunction<ViewRenderable>, IntFunction<Runnable>)`
- `.map(char, IntFunction<ViewRenderable>, Function<Integer, Consumer<ClickContext>>)`
  - The index is the 0-based occurrence of the character in the mask.

```java
final LayoutContainerViewComponent dynamic = PaperComponents.layout()
    .mask(
        "BBBBB",
        "B   B",
        "BBBBB"
    )
    // Alternate items by index for 'B'
    .map('B', idx -> PaperComponents.item(new ItemStack(idx % 2 == 0 ? Material.EMERALD : Material.DIAMOND)))
    // Per-index actions for 'C'
    .map('C',
        idx -> PaperComponents.item(new ItemStack(Material.PAPER)),
        idx -> () -> viewer.sendMessage(Component.text("Clicked C #" + idx))
    )
    .build();
```

Advanced mapping (full slot context):
- `.map(char, SlotConfigurer<V, C>)`
  - Called once per occurrence with `(index, x, y, slot)`.
  - Use the provided `slot` builder to set the item and optional click handler. This gives full control per location and index.

```java
final LayoutContainerViewComponent advanced = PaperComponents.layout()
    .mask(
        "DDDD-",
        "D   -",
        "DDDD-"
    )
    .map('D', (index, x, y, slot) -> {
        final Material mat = (x == 0) ? Material.LIME_STAINED_GLASS_PANE : Material.RED_STAINED_GLASS_PANE;

        slot.item(PaperComponents.item(new ItemStack(mat)))
            .onClick(click -> click.getViewer().sendMessage("D at (" + x + "," + y + ") [#" + index + "]"));
    })
    .build();
```

Notes:
- You can chain multiple `.map` calls for the same character. For any given occurrence, the last applied configuration wins.
- The component’s width/height are derived from the mask.
- Space characters (' ') are treated as empty slots; unmapped non-space characters are ignored.

---

### ⚠️ Placement & Composition Rules

1. **Component Origin**: The coordinates passed to `context.set(x, y, component)` define the origin (top-left corner) of the component within its parent’s grid.

2. **Slot Uniqueness**: A single slot in the parent’s grid can only be the origin for one component per render. Placing two components at the same origin overwrites the earlier one.

```java
// ❌ INVALID: Both components originate at (1, 1).
context.set(1, 1, someComponent);
context.set(1, 1, anotherComponent); // Overwrites someComponent.
```

---

### Complete Example

This example creates a 9x3 layout and places it starting at coordinate `(0, 1)` within a larger 5-row inventory.

```java
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.component.container.LayoutContainerViewComponent;
import dev.mckelle.gui.paper.context.RenderContext;
import net.kyori.adventure.text.Component;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

// Inside a View's render method...
@Override
public void render(@NotNull final RenderContext<Void> context) {
    final LayoutContainerViewComponent profileLayout = PaperComponents.layout()
        .mask(
            "---------",
            "- P S S -", // P = Player Head, S = Stats
            "---------"
        )
        // Border
        .map('-', PaperComponents.item(() -> {
            final ItemStack border = new ItemStack(Material.BLACK_STAINED_GLASS_PANE);
            border.editMeta(meta -> meta.displayName(Component.text(" ")));
            return border;
        }))
        // Player head (assuming PlayerHead is a custom 1x1 component)
        .map('P', new PlayerHead(context.getViewer()))
        // Each 'S' has different item/click based on index
        .map('S',
            idx -> PaperComponents.item(new ItemStack(idx == 0 ? Material.GOLD_INGOT : Material.IRON_INGOT)),
            idx -> click -> click.getViewer().sendMessage("Stat index = " + idx)
        )
        .build();

    // Place the layout. It will occupy rows 1, 2, and 3 of the inventory.
    context.set(0, 1, profileLayout);

    // Alternatively, pass the builder directly (no build() call needed):
    // context.set(0, 1, PaperComponents.layout()
    //     .mask(
    //         "---------",
    //         "- P S S -",
    //         "---------"
    //     )
    //     .map('-', PaperComponents.item(() -> {
    //         final ItemStack border = new ItemStack(Material.BLACK_STAINED_GLASS_PANE);
    //         border.editMeta(meta -> meta.displayName(Component.text(" ")));
    //         return border;
    //     }))
    //     .map('P', new PlayerHead(context.getViewer()))
    //     .map('S',
    //         idx -> PaperComponents.item(new ItemStack(idx == 0 ? Material.GOLD_INGOT : Material.IRON_INGOT)),
    //         idx -> click -> click.getViewer().sendMessage("Stat index = " + idx)
    //     )
    // );
}
```
```