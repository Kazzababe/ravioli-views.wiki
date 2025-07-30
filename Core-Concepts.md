# Core Concepts

Ravioli Views is built on a few simple but powerful concepts inspired by modern web development frameworks like React. Understanding these ideas is the key to unlocking the full potential of the library and writing clean, maintainable, and reactive GUIs.

This page provides a high-level overview of each concept. For a deeper dive, follow the links to the detailed pages.

---

### 1. Components

**Components are the fundamental building blocks of your UI.**

Everything in Ravioli Views is a component, from a single button to an entire paginated shop. A component is a self-contained, reusable piece of code that defines a part of your inventory. You build complex UIs by composing simple components together, just like building with LEGO bricks.

The `View` class you create is the root component, and you can render other components inside it.

---

### 2. Hooks (`useState`, `useRef`, `useEffect`, etc.)

**Hooks are functions that let you "hook into" the library's state and lifecycle features.**

Instead of managing state with instance fields, you use hooks directly inside your `render` method. They provide a powerful and declarative way to add interactivity, manage side effects, and optimize performance.

> **➡️ For a complete list of all built-in hooks and their usage, see the [Hooks Reference](https://github.com/Kazzababe/ravioli-views/wiki/Hooks-Reference) page.**

---

### 3. State (`useState`)

**State is the data that drives your UI.**

State is any information in your component that can change over time and should cause a visual update. The `useState` hook is how you declare a piece of state.

When you update state using its setter function (e.g., `count.set(1)`), Ravioli Views automatically re-renders your component and its children to reflect the new data. This is the core of the library's reactive nature—you change the data, and the UI follows.

> **➡️ Learn more in-depth:** **[Managing State with Hooks](https://github.com/Kazzababe/ravioli-views/wiki/Managing-State-with-Hooks)**

---

### 4. Refs (`useRef`)

**Refs are for data that doesn't cause a re-render.**

Sometimes you need to store information that persists across renders but *shouldn't* trigger a UI update when it changes. This is what refs are for. The `useRef` hook gives you a mutable container for storing things like Bukkit task IDs, cooldown timestamps, or imperative handles.

> **➡️ Learn the crucial difference:** **[State vs. Refs](https://github.com/Kazzababe/ravioli-views/wiki/State-vs.-Refs)**

---

### 5. Side Effects (`useEffect`)

**Side effects are how your components interact with the outside world.**

Your `render` method should be pure—its only job is to describe the UI based on state. Any interaction with external systems (like sending a player message, running a scheduler task, or fetching from a database) is a "side effect."

The `useEffect` hook provides a safe place to run these side effects *after* a render has completed. It also provides a powerful cleanup mechanism to prevent memory leaks, making it perfect for managing tasks and listeners.

> **➡️ Learn how to manage tasks and data fetching:** **[Managing Side Effects with `useEffect`](https://github.com/Kazzababe/ravioli-views/wiki/Managing-Side-Effects-with-useEffect)**

---

### 6. Handling Player Interaction

**Click handlers are how you respond to player input.**

To make your components interactive, you provide a `ClickHandler` callback to the `context.set()` method. This function executes when a player clicks the item in that slot, giving you a `ClickContext` with information about the event.

> **➡️ See it in action:** **[Handling Player Interaction](https://github.com/Kazzababe/ravioli-views/wiki/Handling-Player-Interaction)**

### Next Steps

Now that you have a solid grasp of the core theory, it's a great time to see how these concepts are combined to build real features in the **[Guides & Recipes](https://github.com/Kazzababe/ravioli-views/wiki/Guides-&-Recipes)** section.