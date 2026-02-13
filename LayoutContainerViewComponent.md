# LayoutContainerViewComponent

The `LayoutContainerViewComponent` lets you design complex inventory layouts declaratively using **character masks**. Each character in the mask represents a "channel" that can be mapped to items, click handlers, or nested components.

## Basic Usage

```java
import dev.mckelle.gui.paper.PaperComponents;
import static dev.mckelle.gui.paper.PaperComponents.item;

var layout = PaperComponents.layout()
    .mask(
        "XXXXXXXXX",
        "X       X",
        "X       X",
        "XXXXXXXXX"
    )
    .map('X', item(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)))
    .build();

context.set(0, layout);
```

This creates a 9×4 border frame. Spaces are empty slots; `X` characters are filled with glass panes.

## Mask Syntax

- Each **string** is one row of the inventory
- Each **character** within a string is one slot
- **Space** (`' '`) = empty slot (nothing rendered)
- **Any other character** = a named channel you can map to content
- The mask defines the component's **width** (longest row) and **height** (number of rows)

```java
.mask(
    "AAAAAAAAA",   // Row 0: all 'A' channel
    "B       B",   // Row 1: 'B' on edges, empty in middle
    "B       B",   // Row 2: same
    "CCCC CCCC"    // Row 3: 'C' channel with gap in center
)
```

## Mapping Channels

### Static Item

Map a character to a single `ViewRenderable` for all its occurrences:

```java
.map('X', item(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)))
```

### Item with Click Handler

```java
// Simple runnable
.map('X', item(borderStack), () -> {
    player.sendMessage("Border clicked!");
})

// With click context
.map('X', item(borderStack), (clickContext) -> {
    if (clickContext.getClickType() == ClickType.RIGHT) {
        // right-click logic
    }
})
```

### Dynamic Item by Index

Each occurrence of a character gets a 0-based index. Use it to vary content per slot:

```java
Material[] materials = { Material.DIAMOND, Material.EMERALD, Material.GOLD_INGOT };

.map('I', (index) -> item(new ItemStack(materials[index % materials.length])))
```

### Dynamic Item with Click by Index

```java
.map('I',
    (index) -> item(buildItemForIndex(index)),
    (index) -> (clickContext) -> handleClick(index, clickContext)
)
```

### Full SlotConfigurer

For maximum control, use the `SlotConfigurer` functional interface which receives `(index, x, y, SlotBuilder)`:

```java
.map('S', (index, x, y, slot) -> {
    ItemStack stack = buildItem(index, x, y);

    slot.item(item(stack))
        .onClick((click) -> {
            click.getViewer().sendMessage("Slot at " + x + "," + y);
        });
})
```

**`SlotBuilder` methods:**

| Method | Description |
|---|---|
| `item(ViewRenderable)` | Set the renderable for this slot |
| `onClick(ClickHandler)` | Set the click handler |
| `component(component)` | Place a child component instead |
| `component(component, props)` | Place a child component with props |
| `component(builder)` | Place a built component |
| `component(builder, props)` | Place a built component with props |

### Nested Components

Map a character to a child component:

```java
.component('P', myPaginatedComponent)
.component('V', myVirtualContainer)
.component('T', myTabComponent, new TabProps("weapons"))
```

Or using a builder:

```java
.component('V', PaperComponents.virtual().size(7, 1).handle(handleRef))
```

## Multiple Mappings per Channel

You can call `.map()` multiple times for the same character. Each mapping is applied to successive occurrences in order:

```java
.map('B', (index, x, y, slot) -> {
    // First mapper handles ALL occurrences
    slot.item(item(new ItemStack(Material.STONE)));
})
```

## Complete Example: Shop Layout

```java
public final class ShopView extends ProplessView {

    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.size(6);
        context.title("Item Shop");
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final State<String> category = context.useState("weapons");
        final Ref<PaginatedContainerViewComponent.Handle> pageHandle = context.useRef();
        final ItemStack border = new ItemStack(Material.BLACK_STAINED_GLASS_PANE);

        border.editMeta((itemMeta) -> itemMeta.displayName(Component.empty()));

        final ItemStack prevArrow = new ItemStack(Material.ARROW);

        prevArrow.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Previous Page")));

        final ItemStack nextArrow = new ItemStack(Material.ARROW);

        nextArrow.editMeta((itemMeta) -> itemMeta.displayName(Component.text("Next Page")));

        context.set(0, PaperComponents.layout()
            .mask(
                "XXXXXXXXX",
                "X       X",
                "X       X",
                "X       X",
                "X       X",
                "XXXP NXXX"
            )
            .map('X', item(border))
            .map('P', item(prevArrow), () -> pageHandle.get().previous())
            .map('N', item(nextArrow), () -> pageHandle.get().next())
            .build()
        );

        context.set(1, 1, PaperComponents.<ShopItem>paginated()
            .size(7, 4)
            .loader((page, pageSize, callback) -> {
                final List<ShopItem> items = ShopDatabase.getItems(category.get(), page, pageSize);
                final int total = ShopDatabase.countItems(category.get());

                callback.accept(items, total);
            })
            .renderer((shopItem, index) -> {
                final ItemStack stack = shopItem.toItemStack();
                
                return item(stack);
            })
            .handle(pageHandle)
            .build()
        );
    }
}
```

## Using the Builder

The builder is accessed via `PaperComponents.layout()`:

```java
PaperComponents.layout()
    .mask(...)          // required
    .map(...)           // map channels
    .component(...)     // nest components
    .key("my-layout")   // optional stable identity
    .build();           // returns LayoutContainerViewComponent
```

## Next Steps

- **[PaginatedContainerViewComponent](PaginatedContainerViewComponent)** — Paginated data lists
- **[VirtualContainerViewComponent](VirtualContainerViewComponent)** — Player-editable slots
- **[Components](Components)** — Building your own custom components
