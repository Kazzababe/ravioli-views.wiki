# Data Binding

The data binding system provides **two-way synchronization** between a [VirtualContainerViewComponent](VirtualContainerViewComponent) and an external data source. When the data source changes, the container updates automatically. When a player modifies items in the container, the changes are written back to the data source.

## Overview

```
Data Source  ←→  VirtualContainerDataBinding  ←→  VirtualContainerViewComponent
   (your data)       (mapper + glue)                 (what the player sees)
```

The binding handles:
- **Initial population** — Fills the container with data source contents on first render
- **Data source → Container** — Subscribes to data source changes and syncs them into the GUI
- **Container → Data source** — Writes player-made changes back to the data source via `onBatchChange`
- **Domain filtering** — Optionally validates items against domain rules before allowing placement

## Setting Up a Binding

### 1. Create a Data Source

Choose a built-in implementation or create your own:

```java
// Fixed-size array (e.g., 9-slot crafting grid)
FixedSizeDataSource<MyItem> source = new FixedSizeDataSource<>(9);

// Dynamic list
ListDataSource<MyItem> source = new ListDataSource<>(existingItems);

// Keyed map with stable ordering
MapDataSource<UUID, MyItem> source = new MapDataSource<>(MyItem::id, existingMap);
```

### 2. Create a Binding

A `VirtualContainerDataBinding` connects the data source to the container with two mapper functions:

```java
VirtualContainerDataBinding<MyItem> binding = new VirtualContainerDataBinding<>(
    source,
    item -> item.toItemStack(),       // T → ItemStack (for display)
    itemStack -> MyItem.from(itemStack) // ItemStack → T (for write-back)
);
```

If your data source already stores `ItemStack`s, use the convenience factory:

```java
VirtualContainerDataBinding<ItemStack> binding =
    VirtualContainerDataBinding.ofItemStack(itemStackSource);
```

### 3. Bind to the Container

```java
context.set(0, 0, PaperComponents.virtual()
    .size(9, 3)
    .bind(binding)
    .build()
);
```

That's it. The container will automatically populate from the data source, subscribe to changes, and write player modifications back.

## Constructor Options

```java
// Without domain filter
new VirtualContainerDataBinding<>(dataSource, toItemStack, fromItemStack)

// With domain filter
new VirtualContainerDataBinding<>(dataSource, toItemStack, fromItemStack, domainFilter)
```

| Parameter | Type | Description |
|---|---|---|
| `dataSource` | `VirtualContainerDataSource<T>` | The backing data source |
| `toItemStack` | `Function<T, ItemStack>` | Converts a domain object to the displayed ItemStack |
| `fromItemStack` | `Function<ItemStack, T>` | Converts a player-placed ItemStack back to a domain object. Return `null` for air/empty. |
| `domainFilter` | `Predicate<T>` (optional) | Items placed by the player are converted via `fromItemStack` first, then tested. Rejected items can't be placed. |

## Built-in Data Sources

All data sources extend `AbstractVirtualContainerDataSource`, which provides `ReadWriteLock`-based thread safety and subscription management.

### FixedSizeDataSource\<T\>

Backed by a fixed-length array. The size never changes. Setting a slot to `null` clears it without shrinking.

```java
FixedSizeDataSource<ShopListing> source = new FixedSizeDataSource<>(27);

source.setItem(0, new ShopListing("Sword", 100));
source.setItem(1, new ShopListing("Shield", 75));

// Read
ShopListing item = source.getItem(0);
List<ShopListing> all = source.getItems();

// Remove (sets slot to null)
ShopListing removed = source.removeItem(0);
```

**Best for:** Crafting grids, fixed-slot UIs, furnace inputs.

### ListDataSource\<T\>

Backed by a dynamically-sized `ArrayList`. Items can be added and removed, and the list grows or shrinks accordingly.

```java
ListDataSource<TradeItem> source = new ListDataSource<>();
// Or with initial items:
ListDataSource<TradeItem> source = new ListDataSource<>(existingItems);

source.setItem(0, new TradeItem("Wheat", 10));  // grows list if needed
TradeItem removed = source.removeItem(0);        // shrinks list
```

**Best for:** Dynamic collections, trade inventories, item lists.

### MapDataSource\<K, T\>

Backed by a `LinkedHashMap` for stable iteration order. Items are keyed by a domain key extracted via a function.

```java
MapDataSource<UUID, ShopListing> source = new MapDataSource<>(ShopListing::id);
// Or with initial data:
MapDataSource<UUID, ShopListing> source = new MapDataSource<>(ShopListing::id, existingMap);
```

**Extra methods:**

| Method | Description |
|---|---|
| `getByKey(K key)` | Lookup by key |
| `put(K key, T item)` | Insert or replace by key (preserves position if exists, appends if new) |
| `removeByKey(K key)` | Remove by key |

**Best for:** Keyed entities, shop listings, player collections with stable IDs.

## VirtualContainerDataSource Interface

All data sources implement this interface:

| Method | Description |
|---|---|
| `getItem(int index)` | Get item at index |
| `getItems()` | Snapshot copy of all items |
| `size()` | Number of slots |
| `setItem(int index, T item)` | Set item (null to clear), notifies subscribers |
| `setItem(int index, T item, boolean notify)` | Set item with optional notification control |
| `removeItem(int index)` | Remove and return item at index |
| `subscribe(Runnable onChange)` | Subscribe to change notifications |
| `unsubscribe(Subscription)` | Remove a subscription |
| `notifySubscribers()` | Manually fire change notifications |
| `acquireAndOperate(Consumer)` | Thread-safe bulk operation with write lock |

### Thread-Safe Bulk Operations

Use `acquireAndOperate` for multi-step mutations that should be atomic:

```java
source.acquireAndOperate(ds -> {
    ds.setItem(0, itemA, false);  // suppress individual notifications
    ds.setItem(1, itemB, false);
    ds.setItem(2, itemC, false);
    ds.notifySubscribers();       // single notification for all changes
});
```

## Combining Binding with Custom Callbacks

You can still use `onChange` and `onBatchChange` alongside a binding. The binding's batch handler fires first, then your custom handler:

```java
PaperComponents.virtual()
    .size(9, 3)
    .bind(binding)
    .onChange(event -> {
        // Fires for each individual slot change
        event.player().sendMessage("Slot " + event.slot() + " changed!");
    })
    .onBatchChange(event -> {
        // Fires after the binding has written changes to the data source
        recalculateTotals();
    })
    .build()
```

## Complete Example: Shop Editor

```java
public final class ShopEditorView extends View<ShopEditorProps> {
    @Override
    public void init(@NotNull final InitContext<ShopEditorProps> context) {
        context.size(4);
        context.title("Edit Shop: " + context.getProps().shopName());
    }

    @Override
    public void render(@NotNull final RenderContext<ShopEditorProps> context) {
        final ShopEditorProps props = context.getProps();
        final MapDataSource<UUID, ShopListing> dataSource = props.dataSource();

        final VirtualContainerDataBinding<ShopListing> binding = new VirtualContainerDataBinding<>(
            dataSource,
            listing -> listing.toItemStack(),
            itemStack -> ShopListing.fromItemStack(itemStack),
            listing -> listing.price() > 0  // Only allow items with a valid price
        );

        // Border
        context.set(0, PaperComponents.layout()
            .mask(
                "XXXXXXXXX",
                "X       X",
                "X       X",
                "XXXXSXXXX"
            )
            .map('X', PaperComponents.item(borderStack()))
            .map('S', PaperComponents.item(saveButton()), () -> {
                saveShop(dataSource);
                context.getViewer().sendMessage(Component.text("Shop saved!", NamedTextColor.GREEN));
            })
            .build()
        );

        // Bound virtual container
        context.set(1, 1, PaperComponents.virtual()
            .size(7, 2)
            .bind(binding)
            .onChange(event -> {
                int localSlot = event.handle().toLocalSlot(event.slot());
                event.player().sendMessage("Listing slot " + localSlot + " updated");
            })
            .build()
        );
    }
}
```

## Next Steps

- **[VirtualContainerViewComponent](VirtualContainerViewComponent)** — Full virtual container reference
- **[LayoutContainerViewComponent](LayoutContainerViewComponent)** — Mask-driven grid layouts
- **[State Management](State-Management)** — Reactive state and refs
