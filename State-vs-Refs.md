# State vs. Refs

In Ravioli Views, both `useState` and `useRef` are hooks that let you store data that persists across re-renders. However, they have one critical difference that defines how and when you should use them.

Understanding this difference is key to writing efficient and bug-free components.

---

### `useState`: For Data the User Sees

As we learned in the **[Managing State with Hooks](https://github.com/Kazzababe/ravioli-views/wiki/Managing-State-with-Hooks)** guide, `useState` is for data that directly affects the rendered output.

-   It holds a value.
-   When you update it with `.set()`, it tells Ravioli Views to **schedule a re-render** of your component.
-   The component's `render` method runs again with the new state value, updating the UI.

**Use `useState` when a change in the data should be visible to the player.**

```java
// This state change WILL cause the GUI to update.
final IntegerState count = context.useState(0);
count.increment(); // Triggers a re-render
```

---

### `useRef`: For Data Behind the Scenes

A `useRef` hook also gives you a container that holds a mutable value, called a "ref". However, it has a different behavior:

-   It holds a value that persists for the lifetime of the component.
-   When you update it with `.set()`, it **does not** cause a re-render. The change is silent.

Think of a ref as an instance variable for your component. It's a box where you can keep track of information without affecting what the player sees.

**Use `useRef` for any data that needs to be stored but doesn't directly control the visual output.**

```java
// This ref change will NOT cause the GUI to update.
final Ref<Integer> taskID = context.useRef(-1);

taskID.set(myBukkitTask.getTaskId()); // Does NOT trigger a re-render
```

---

### Key Differences at a Glance

| Feature              | `useState`                                       | `useRef`                                                      |
| :------------------- | :----------------------------------------------- | :------------------------------------------------------------ |
| **Causes Re-render?**| ✅ **Yes** | ❌ **No** |
| **Primary Use Case** | Data that the user sees (item names, amounts, etc.) | Internal data (task IDs, cooldowns, imperative handles, etc.) |
| **How to Update** | `state.set(newValue)`                            | `ref.set(newValue)`                                           |

---

#### Rule of Thumb

Here's the simplest way to decide:

> If a change in the value should cause a visual update for the player, use **`useState`**. For everything else, use **`useRef`**.

### Next Steps

Now that you understand how to store data, let's learn how to perform actions in response to data changes. This is where the most powerful hook comes in.

-   Continue to **[Managing Side Effects with `useEffect`](https://github.com/Kazzababe/ravioli-views/wiki/Managing-Side-Effects-with-useEffect)**.