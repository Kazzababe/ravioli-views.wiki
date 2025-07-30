# Managing Side Effects with `useEffect`

Your `render` method should be focused on one thing: describing what the UI looks like based on the current state and props. But what happens when you need to interact with the "outside world"? For example:

-   Fetching data from a database or a web API.
-   Scheduling a Bukkit task.
-   Temporarily subscribing to event.

These are called **side effects**, and running them directly inside your `render` method can cause bugs and performance issues. The `useEffect` hook provides a safe and predictable way to handle them.

---

### The `useEffect` Hook

The `useEffect` hook lets you run code in response to the component's lifecycle. It runs *after* a render has completed.

Its signature has two parts:

```java
context.useEffect(
    // 1. The Effect Function:
    // This runs after the render. It MUST return a cleanup function.
    () -> {
        System.out.println("Effect is running!");
        
        // Return the cleanup function
        return () -> {
            System.out.println("Cleaning up the effect!");
        };
    },

    // 2. The Dependency Array:
    // A list of state/prop values. The effect only re-runs if a value
    // in this list has changed since the last render.
    List.of(someState.get()) 
);
```

---

### Controlling When the Effect Runs

The dependency array is the most important part of `useEffect`. It gives you precise control over the effect's execution.

#### 1. Running Once on Mount

To run an effect only when the component is first displayed (or "mounts"), provide an **empty dependency array**. This is perfect for initial setup, like fetching data.

```java
// This effect runs only once.
context.useEffect(
    () -> {
        final Player player = context.getViewer();
        player.sendMessage("Your profile is loading...");
        
        // Fetch data from a database...
        
        return () -> {}; // No cleanup needed
    },
    List.of() // Empty array means "don't re-run"
);
```

#### 2. Running on State Change

To run an effect whenever a specific piece of state changes, include that state in the dependency array. This is how you react to changes.

Our **`useCooldown`** hook is a perfect example of this pattern. It watches the `readyAtTimestamp` state, and whenever that timestamp changes, the effect re-runs to schedule a new task.

```java
// Inside the useCooldown hook...
final LongState readyAtTimestamp = context.useState(0L);

context.useEffect(
    () -> {
        // This logic runs every time readyAtTimestamp is updated...
        final long delay = readyAtTimestamp.get() - System.currentTimeMillis();
        final Scheduler.TaskHandle task = context.getScheduler().runLater(/*...*/);
        
        // The cleanup function cancels the old task before a new one is made.
        return task::cancel;
    },
    List.of(readyAtTimestamp.get()) // Dependency: re-run if this value changes.
);
```

---

### The Cleanup Function

The `Runnable` you return from your effect function is critical for preventing memory leaks and bugs. The library guarantees that this cleanup function will be called in two situations:

1.  **Before the effect runs again**: If a dependency changes, the old effect's cleanup is run before the new effect is executed.
2.  **When the component unmounts**: If the component is removed from the UI, its final cleanup function is run.

This makes it the perfect place to cancel scheduler tasks, unregister listeners, or close connections.

---

### ⚠️ A Note on Object and Collection Dependencies

This is a critical rule for using `useEffect` correctly. The dependency check is **shallow**, meaning it compares object references, not their contents.

If your dependency is a `List`, `Map`, or any other mutable object, you **must create a new instance** of that object when you update it. Mutating the object in-place will not trigger the effect.

#### Incorrect Example: Mutating a List

```java
final State<List<String>> names = context.useState(new ArrayList<>());

// This will NOT work as expected!
context.set(0, 0, ADD_BUTTON, (click) -> {
    // We are mutating the existing list. The reference in `names` doesn't change.
    final List<String> currentNames = names.get();
    currentNames.add("New Name");
    names.set(currentNames); // The effect below will not run!
});

context.useEffect(
    () -> {
        System.out.println("Names list changed!"); // This message will only print once.
        return () -> {};
    },
    List.of(names.get()) // The dependency is the list reference, which never changes.
);
```

#### Correct Example: Creating a New List

To fix this, always create a new collection when you update it. This changes the reference and allows `useEffect` to detect the change.

```java
final State<List<String>> names = context.useState(new ArrayList<>());

// This is the correct way.
context.set(0, 0, ADD_BUTTON, (click) -> {
    // Create a NEW list based on the old one.
    final List<String> newNames = new ArrayList<>(names.get());
    newNames.add("New Name");
    names.set(newNames); // This updates the reference and triggers the effect!
});

context.useEffect(
    () -> {
        System.out.println("Names list changed!"); // This will print on every add.
        return () -> {};
    },
    List.of(names.get())
);
```

> **Rule of Thumb:** Treat state objects and collections as if they were immutable. Instead of changing them, create a new version with your changes.

### Next Steps

You now have all the core tools to build powerful, reactive GUIs!

-   Head over to the **[Guides & Recipes](https://github.com/Kazzababe/ravioli-views/wiki/Guides-&-Recipes)** page to see practical examples of how to combine these concepts to build complex features.