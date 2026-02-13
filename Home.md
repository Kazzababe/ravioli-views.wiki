# Ravioli Views

**A modern, React-inspired GUI library for Paper/Spigot servers.**

Ravioli Views lets you build inventory-based UIs using a declarative, component-based architecture with hooks — so you can describe complex, reactive interfaces as simple Java objects instead of writing slot-by-slot code.

> **Platform note:** While the framework's architecture is designed to support multiple server platforms in the future, all wiki content and examples are currently written for **Paper** (1.20.x and 1.21+).

---

## Why Ravioli Views?

**Traditional approach** — imperative, error-prone, tightly coupled:

```java
final Inventory inventory = Bukkit.createInventory(null, 27, "My GUI");
final ItemStack border = new ItemStack(Material.GRAY_STAINED_GLASS_PANE);

for (int i = 0; i < 27; i++) {
    inventory.setItem(i, border);
}
inventory.setItem(13, diamondItem);
// manually track click handlers, state, cleanup...
```

**Ravioli Views** — declarative, composable, reactive:

```java
public class MyView extends ProplessView {
    @Override
    public void init(InitContext<Void> context) {
        context.size(3);
        context.title("My GUI");
    }

    @Override
    public void render(RenderContext<Void> context) {
        final IntegerState count = context.useState(0);

        context.set(0, PaperComponents.layout()
            .mask("XXXXXXXXX", "XXXXCXXXX", "XXXXXXXXX")
            .map('X', PaperComponents.item(new ItemStack(Material.GRAY_STAINED_GLASS_PANE)))
            .map('C', PaperComponents.item(diamondItem), (click) -> {
                count.set(count.get() + 1);
            })
            .build()
        );
    }
}
```

State changes automatically trigger efficient re-renders — only the slots that actually changed are updated.

---

## Wiki Contents

### Getting Started
- **[Installation](Installation)** — Add the dependency and bootstrap `ViewManager`
- **[Getting Started](Getting-Started)** — Build your first view in 5 minutes

### Core Concepts
- **[Views & Lifecycle](Views-and-Lifecycle)** — `init`, `render`, `close` and inventory types
- **[State Management](State-Management)** — Reactive `State<T>`, mutable `Ref<T>`, and auto-batching
- **[Hooks](Hooks)** — `useEffect`, `useTimer`, `useMemo`, `useEvent`, and more
- **[Custom Components](Components)** — Build reusable UI building blocks

### Built-in Components
- **[LayoutContainerViewComponent](LayoutContainerViewComponent)** — Mask-driven grid layouts
- **[PaginatedContainerViewComponent](PaginatedContainerViewComponent)** — Paginated data lists
- **[VirtualContainerViewComponent](VirtualContainerViewComponent)** — Player-editable item slots
- **[Data Binding](Data-Binding)** — Two-way sync between virtual containers and data sources

### Advanced
- **[Rendering & Reconciliation](Rendering-and-Reconciliation)** — How the diff engine works
- **[Debugging](Debugging)** — Render tracing and troubleshooting

---

## Quick Links

- [GitHub Repository](https://github.com/Kazzababe/ravioli-views)
- [Maven Central](https://central.sonatype.com/artifact/dev.mckelle/ravioli-views-paper)
- [MIT License](https://opensource.org/license/mit)
