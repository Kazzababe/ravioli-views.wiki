# Guides & Recipes

Welcome to the Guides & Recipes section! While the **[Core Concepts](https://github.com/Kazzababe/ravioli-views/wiki/Core-Concepts)** pages explain the "what" and "why" of the library, these guides focus on the "how."

This section is divided into two parts. The first covers how to use the powerful components that come with the library. The second dives into more advanced patterns, teaching you how to build your own components and structure complex applications.

---

### Component Usage Guides

Learn how to use the foundational components included with Ravioli Views to build common UI patterns.

-   **[Creating a Static Layout](https://github.com/Kazzababe/ravioli-views/wiki/Creating-a-Static-Layout)**
    > Use the `LayoutContainerViewComponent` to design decorative or complex static menus with a simple character mask. Perfect for borders, info panels, and hub menus.

-   **[Accepting Player Items (VirtualContainer)](https://github.com/Kazzababe/ravioli-views/wiki/Accepting-Player-Items)**
    > A deep dive into the `VirtualContainerViewComponent`. Learn how to create editable areas for players, filter which items they can input, react to changes, and interact with the container's contents using an imperative handle.

-   **[Displaying Dynamic Lists (Pagination)](https://github.com/Kazzababe/ravioli-views/wiki/Displaying-Dynamic-Lists)**
    > Learn how to display large, dynamic collections of items using the `PaginatedContainerViewComponent`. This guide covers both synchronous and asynchronous data loading.

---

### Advanced Topics & Architectural Patterns

Ready to take your skills to the next level? These guides cover the patterns and techniques for building your own reusable components and managing the architecture of complex GUIs.

-   **[Creating Your Own Components](https://github.com/Kazzababe/ravioli-views/wiki/Creating-Your-Own-Components)**
    > Learn the fundamentals of building your own reusable components by extending `ViewComponent`. This guide covers how to accept props, manage internal state, and encapsulate logic to keep your `View` classes clean and organized.

-   **[Component Composability](https://github.com/Kazzababe/ravioli-views/wiki/Component-Composability)**
    > Discover the core principle of a component-based library: building complex UIs by nesting components within each other. This guide explains how to create a sophisticated interface by combining simple, single-purpose components.

-   **[Imperative Handles Explained](https://github.com/Kazzababe/ravioli-views/wiki/Imperative-Handles-Explained)**
    > Sometimes you need to control a child component from its parent (e.g., "go to the next page"). This guide explains the concept of imperative handles, why they are a powerful "escape hatch," and how to use them with `useRef` to create components with an external API.