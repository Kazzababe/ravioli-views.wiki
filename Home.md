# Welcome to the Ravioli Views Wiki!

Ravioli Views is a modern, **React-inspired** GUI library for Paper/Spigot servers that uses a **declarative**, **component-based** architecture with **hooks** to simplify the creation of complex, reactive inventory UIs.

### 🚀 Getting Started

If you're new to Ravioli Views, we recommend following this path to get up and running:

1.  **[Installation](https://github.com/Kazzababe/ravioli-views/wiki/Installation)**: Add the library to your project.
2.  **[Your First View](https://github.com/Kazzababe/ravioli-views/wiki/Your-First-View)**: A step-by-step tutorial to create a simple GUI.
3.  **[Core Concepts](https://github.com/Kazzababe/ravioli-views/wiki/Core-Concepts)**: Understand the key ideas like Components, State, and Hooks that make this library powerful.

### 📚 Quick Links

Already familiar with the basics? Here are some quick links to important pages:

* [Component Reference](https://github.com/Kazzababe/ravioli-views/wiki/Components)
* [Hook Reference](https://github.com/Kazzababe/ravioli-views/wiki/Hooks)
* [Guides & Recipes](https://github.com/Kazzababe/ravioli-views/wiki/Guides-&-Recipes)

### 🍦 A Quick Taste

Ravioli Views lets you write GUIs that react to changes in state, just like modern web frameworks. No more manual inventory updates!

Here's a simple counter component:

```java
public final class CounterView extends View<Void> {
    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.setTitle("Simple Counter");
        context.setSize(3); // 3 rows (Could alternatively use 27, 9 * 3, here as well; same thing)
    }

    @Override
    public void render(@NotNull final RenderContext<Void> context) {
        final IntegerState count = context.useState(0);

        // The display item automatically updates when `count` changes!
        context.set(13, PaperComponents.item(() -> {
            final ItemStack itemStack = new ItemStack(Material.PAPER, count.get());

            itemStack.editMeta((itemMeta) -> {
                itemMeta.displayName(Component.text("Count = " + count.get()));
            });
        });

        // Buttons to modify the state
        context.set(12, PaperComponents.item(new ItemStack(Material.RED_STAINED_GLASS_PANE)),
            (click) -> count.decrement()
        );
        context.set(14, PaperComponents.item(new ItemStack(Material.GREEN_STAINED_GLASS_PANE)),
            (click) -> count.increment()
        );
    }
}
```

### ✅ Compatibility

The library is built to support modern Minecraft servers.

**Platforms**

| Software | Minimum Library Version | Status       |
| :------- | :----------------- | :----------- |
| Paper    | `1.0.0`            | ✅ Supported |
| Folia    | `1.0.0`            | ✅ Supported |
| Minestom | N/A                | ❌ N/A       |

**Minecraft Versions**

| MC Version | Minimum Library Version | Status       |
| :--------- | :----------------- | :----------- |
| 1.20.x     | `1.0.0`            | ✅ Supported |
| 1.21.x     | `1.0.0`            | ✅ Supported |

### 💬 Help

* **Found a bug?** Please report it on our [Issue Tracker](https://github.com/Kazzababe/ravioli-views/issues).