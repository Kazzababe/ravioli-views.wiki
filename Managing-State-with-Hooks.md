# Managing State with Hooks

So far, we've created a view with a clickable item, but the content itself never changes. To build truly dynamic and interactive GUIs, you need a way to manage data that changes over time. This is called **state**.

Ravioli Views uses a system called **Hooks** to manage state. The most important hook is `useState`.

---

### What is State?

In simple terms, **state is any data that can change and should cause the UI to update**. Think of it as a variable for your component. When you change that variable using its special setter function, Ravioli Views automatically re-runs your `render` method to reflect the new data.

This means you never have to manually update an `ItemStack` in an inventory again. You just change the state, and the view updates itself.

---

### The `useState` Hook

The `useState` hook is a function that adds state to your view.

-   **Declaration**: You call it at the top of your `render` method to create a piece of state.
-   **Reading**: You use the `.get()` method on the returned `State` object to get its current value.
-   **Updating**: You use the `.set()` method to update the value. **Calling `.set()` is what triggers a re-render.**

```java
// At the top of your render method:
final IntegerState count = context.useState(0); // 0 is the initial value

// Later, to read the value:
player.sendMessage("The current count is " + count.get());

// Later, to update the value (this will cause a re-render):
count.set(count.get() + 1);
```

---

### Example: A Simple Counter

Let's build the classic counter example to see `useState` in action. This view will display a number that can be increased or decreased by clicking buttons.

#### 1. The `CounterView` Class

Create a new `View` class.

```java
// src/main/java/com/yourplugin/gui/CounterView.java

import dev.mckelle.gui.paper.view.View;
import dev.mckelle.gui.paper.context.InitContext;
import net.kyori.adventure.text.Component;
import org.jetbrains.annotations.NotNull;

public final class CounterView extends View<Void> {
    @Override
    public void init(@NotNull final InitContext<Void> context) {
        context.setTitle(Component.text("Counter"));
        context.setSize(3);
    }

    // Render method will go here next...
}
```

#### 2. The `render` Method with State

Inside `render`, we'll call `useState` to create our `count` state. We'll then use its value to display the center item and update it in the click handlers for the buttons.

```java
// Inside CounterView.java

import dev.mckelle.gui.api.state.IntegerState;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.context.RenderContext;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;

// ...

@Override
public void render(@NotNull final RenderContext<Void> context) {
    // 1. Declare the state. The initial value is 0.
    final IntegerState count = context.useState(0);

    // 2. Use the state's value to render the display item.
    // This item will automatically update whenever `count` changes.
    context.set(4, 1, PaperComponents.item(() -> {
        final ItemStack itemStack = new ItemStack(Material.EMERALD, Math.max(1, count.get()));
        itemStack.editMeta(itemMeta ->
            itemMeta.displayName(Component.text("§aCount: " + count.get()))
        );
        return itemStack;
    }));

    // 3. Use the state's convenience methods to update it on click.
    // Calling .increment() or .decrement() will trigger a re-render.
    context.set(3, 1, PaperComponents.item(() -> new ItemStack(Material.RED_STAINED_GLASS_PANE)),
        (clickContext) -> count.decrement()
    );
    context.set(5, 1, PaperComponents.item(() -> new ItemStack(Material.GREEN_STAINED_GLASS_PANE)),
        (clickContext) -> count.increment()
    );
}
```

#### 3. Register and Open

Don't forget to register `new CounterView()` in your `ViewManager` and create a way to open it, just like you did for the `WelcomeView`. When you run it, you'll have a fully working, reactive counter!

---

### The Rules of Hooks

Hooks are powerful, but they rely on a consistent call order to work correctly. You must follow these two rules:

1.  **Only call Hooks at the top level of your `render` method.** Do not call them inside loops, conditions, or nested functions.
2.  **Only call Hooks from within a `View`'s `render` method.**

Following these rules ensures that your state is preserved correctly between re-renders.

### Next Steps

State is for data that is actively part of your UI. But what about data that needs to persist without causing re-renders, or logic that needs to run in response to a state change?

-   To learn about managing side effects (like running a task after a state change), read **[Managing Side Effects with `useEffect`](https://github.com/Kazzababe/ravioli-views/wiki/Managing-Side-Effects-with-useEffect)**.
-   To understand the difference between `useState` and `useRef`, head to the **[State vs. Refs](https://github.com/Kazzababe/ravioli-views/wiki/State-vs.-Refs)** page.