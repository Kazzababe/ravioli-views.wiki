# Imperative Handles Explained

In Ravioli Views, the flow of data is typically one-way: a parent component passes data down to a child component as **props**. This is called a declarative pattern, and it makes your UI predictable.

However, sometimes you need to break this pattern. You might need a parent to *command* a child to do something, like "go to the next page" or "clear your contents." This is an **imperative** action.

**Imperative Handles** are the official "escape hatch" for these situations. They allow a child component to expose a specific set of functions that its parent can call.

---

### How it Works: The `useRef` Hook

Imperative handles are always exposed through a `Ref`. The pattern is as follows:

1.  **Parent Component**: Creates a `Ref` using `context.useRef()`.
2.  **Parent Component**: Passes this empty `Ref` to the child component's constructor.
3.  **Parent Component**: Places the child component using `context.set()`.
4.  **Child Component**: On its first render, it creates its `Handle` object and puts it into the `Ref` that was passed down (`handleRef.set(myHandle)`).
5.  **Parent Component**: After the first render, the `Ref` is now populated, and the parent can access the handle's methods (`myHandleRef.get().someMethod()`).

---

### Example: Controlling the `PaginatedContainer`

The `PaginatedContainerViewComponent` is the primary use case for this pattern. The parent view needs to tell the container when to change pages by calling `handle.next()` or `handle.previous()`.

```java
// In the parent View's render method...

import dev.mckelle.gui.api.state.Ref;
import dev.mckelle.gui.core.component.PaginatedContainerViewComponent;
import dev.mckelle.gui.paper.PaperComponents;
import dev.mckelle.gui.paper.context.RenderContext;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

@Override
public void render(@NotNull final RenderContext<Void> this.context) {
    // 1. The parent creates an empty Ref.
    final Ref<PaginatedContainerViewComponent.Handle> paginationHandle = this.context.useRef();

    // 2. The parent creates the child component, passing the empty Ref in its constructor.
    final PaginatedContainerViewComponent<Player> container = PaperComponents.paginatedContainer(
        7, 3,
        (page, callback) -> { /* ... loader logic ... */ },
        (item, index) -> { /* ... cell renderer logic ... */ },
        paginationHandle // The ref is passed here
    );

    // 3. The parent places the child component.
    this.context.set(1, 1, container);

    // 5. On subsequent renders, the parent can access the handle.
    final PaginatedContainerViewComponent.Handle handle = paginationHandle.get();
    
    // ⚠️ The handle is null on the first render, so we must check for its presence.
    if (handle != null) {
        if (handle.currentPage() < handle.totalPages() - 1) {
            this.context.set(5, 4, PaperComponents.item(() -> new ItemStack(Material.ARROW)), (click) -> {
                handle.next(); // Commanding the child component
                this.context.requestUpdate();
            });
        }
    }
}
```

Inside the `PaginatedContainerViewComponent` (this is pseudo-code for the library's internal logic):

```java
// Inside the PaginatedContainer's render method...

public void render(@NotNull final RenderContext<Void> this.context) {
    // The component receives the handleRef through its constructor/props.
    final Ref<Handle> handleRef = this.handleRef;

    // 4. On its first render, the child populates the ref.
    if (handleRef.isEmpty()) {
        final Handle myHandle = new Handle() {
            // ... implementation of next(), previous(), etc.
        };
        handleRef.set(myHandle);
    }
}
```

### Summary

Imperative handles are a powerful but advanced feature. You should always try to solve problems with props and state first. However, when you need to manage focus, trigger animations, or command a child component, they are the right tool for the job.