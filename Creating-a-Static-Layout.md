# LayoutContainerViewComponent

The `LayoutContainerViewComponent` is a powerful component for creating GUIs with a fixed, decorative structure. It allows you to design complex layouts declaratively using a character-based mask, making it ideal for borders, dividers, and static menus.

---

### Creation

You create an instance of the component using the `PaperComponents.layoutContainer` factory method.

The dimensions of the component are determined by the string array passed to the factory. Each string represents a row, and the length of the strings determines the width. All rows must have the same length.

```java
// This creates a 9x3 component.
final LayoutContainerViewComponent layout = PaperComponents.layoutContainer(
    "GGGGGGGGG",
    "G       G",
    "GGGGXGGGG"
);
```

---

### Configuration

The component is configured by chaining `.map()` calls to associate characters in your mask with specific items and optional click handlers.

Static mappings:
- `.map(char, ViewRenderable)`: Renders a static item for every occurrence of the character.
- `.map(char, ViewRenderable, ClickHandler)`: Renders an item with an attached click handler.
- Space characters (`' '`) in the mask are always ignored, leaving the corresponding slots empty.
- Unmapped characters are ignored.

```java
layout
    .map('G', PaperComponents.item(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)))
    .map('X', PaperComponents.item(new ItemStack(Material.BARRIER)), click -> click.getViewer().closeInventory());
```

Dynamic (index-based) mappings:
- `.map(char, IntFunction<ViewRenderable>)`: Item can vary by the 0-based occurrence index of the character in the mask.
- `.map(char, IntFunction<ViewRenderable>, IntFunction<ClickHandler<V, C>>)`
  - Both item and click handler can vary by occurrence index.

```java
// Each 'B' occurrence gets a different item based on its 0-based index.
layout.map('B', index ->
    PaperComponents.item(new ItemStack(index % 2 == 0 ? Material.EMERALD : Material.DIAMOND))
);

// Different click behavior per index.
layout.map('C',
    index -> PaperComponents.item(new ItemStack(Material.PAPER)),
    index -> (click -> click.getViewer().sendMessage("Clicked C #" + index))
);
```

Advanced mapping (full slot context):
- `.map(char, SlotConfigurer<V, C>)`
  - Called once per occurrence with `(index, x, y, SlotBuilder)`.
  - Use the builder to set the item and optional click handler. This gives you full control based on location and index.

```java
layout.map('D', (index, x, y, slot) -> {
    final Material mat = (x == 0) ? Material.LIME_STAINED_GLASS_PANE : Material.RED_STAINED_GLASS_PANE;

    slot.item(PaperComponents.item(new ItemStack(mat)))
        .onClick(click -> click.getViewer().sendMessage("D at (" + x + "," + y + ") [#" + index + "]"));
});
```

Notes:
- You can chain multiple `.map` calls for the same character; the last applied configuration for a slot wins.
- The component’s width/height are derived from the mask.

---

### ⚠️ Placement & Composition Rules

Understanding how to place a `LayoutContainerViewComponent` is essential for using it correctly.

1. **Component Origin**: The coordinates you provide to `context.set(x, y, component)` define the origin (the top-left corner) of that component within its parent's grid.

2. **Slot Uniqueness**: A single slot in a parent's grid can only be the origin for one component. Placing two components at the same origin will result in the second one overwriting the first.

```java
// ❌ INVALID: Both components are trying to originate from the same slot (1, 1).
context.set(1, 1, new SomeComponent());
context.set(1, 1, new AnotherComponent()); // This will overwrite SomeComponent.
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

// Inside a View's render method...
@Override
public void render(@NotNull final RenderContext<Void> context) {
    // 1. Create and configure the component instance
    final LayoutContainerViewComponent profileLayout = PaperComponents.layoutContainer(
        "---------",
        "- P S S -", // P = Player Head, S = Stats
        "---------"
    )
    .map('-', PaperComponents.item(() -> {
        final ItemStack border = new ItemStack(Material.BLACK_STAINED_GLASS_PANE);
        border.editMeta(meta -> meta.displayName(Component.text(" ")));
        return border;
    }))
    .map('P', new PlayerHead(context.getViewer())) // Assuming PlayerHead is a custom 1x1 component
    // Each 'S' occurrence has a different item/click based on index
    .map('S',
        index -> PaperComponents.item(new ItemStack(index == 0 ? Material.GOLD_INGOT : Material.IRON_INGOT)),
        index -> (click -> click.getViewer().sendMessage("Stat index = " + index))
    );

    // 2. Place the configured component into the view at a specific origin.
    // The layout will occupy rows 1, 2, and 3 of the inventory.
    context.set(0, 1, profileLayout);
}
```
```