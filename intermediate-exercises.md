# Intermediate CSS Exercises

These exercises build upon the beginner concepts and introduce more complex CSS properties and techniques, including responsive design, advanced selectors, and transitions.

## Exercise 1: Responsive Navigation Bar

**Goal:** Create a responsive navigation bar that changes layout on smaller screens.

**Instructions:**
1. Create `navbar.html` and `navbar.css`.
2. In `navbar.html`, create a navigation bar with a brand/logo on the left and a list of navigation links on the right.
3. In `navbar.css`:
   - Use Flexbox to arrange the brand and navigation links horizontally on larger screens.
   - Style the navigation links (remove bullet points, add spacing).
   - Implement a media query for screens smaller than `768px`.
   - Inside the media query, change the navigation bar to a stacked layout (e.g., brand on top, links below) or hide the links and show a hamburger icon (you don't need to implement the JavaScript for the hamburger, just the CSS for its appearance).

**Expected Output:** A horizontal navigation bar on desktop that transforms into a vertical stack or shows a hamburger icon on smaller screens.

## Exercise 2: Advanced Selectors and Specificity

**Goal:** Practice using advanced selectors and understand CSS specificity.

**Instructions:**
1. Create `advanced-selectors.html` and `advanced-selectors.css`.
2. In `advanced-selectors.html`, create:
   - A `div` with class `card`.
   - Inside the `card`, an `<h2>` and a `<p>`.
   - Several `<a>` tags, some with `target="_blank"` attribute.
   - A list (`<ul>`) with some `<li>` items, and make one `<li>` the `first-child` and another the `last-child`.
3. In `advanced-selectors.css`:
   - Style all `<a>` tags to be blue.
   - Use an attribute selector to make `<a>` tags with `target="_blank"` red.
   - Use a descendant selector to style `<p>` tags inside `.card` with a specific font size and color.
   - Use pseudo-classes (`:first-child`, `:last-child`, `:nth-child(odd)`) to style list items differently.
   - Create a rule that uses an ID selector and a class selector (e.g., `#main-container .card`) and observe its specificity compared to a simple class selector.

**Expected Output:** Elements styled according to the specificity rules, demonstrating how different selectors override each other.

## Exercise 3: Custom Properties (CSS Variables)

**Goal:** Use CSS custom properties to manage design tokens and create a theme.

**Instructions:**
1. Create `css-variables.html` and `css-variables.css`.
2. In `css-variables.html`, create a few elements (e.g., `div`s, `button`s, `p` tags).
3. In `css-variables.css`:
   - Define several custom properties on the `:root` pseudo-class for colors (e.g., `--primary-color`, `--secondary-color`, `--text-color`).
   - Use these custom properties to style your HTML elements (e.g., `background-color: var(--primary-color);`).
   - Create a class (e.g., `.dark-theme`) that redefines some of these custom properties to create a dark theme.
   - Apply the `.dark-theme` class to one of your `div`s to see the theme change locally.

**Expected Output:** Elements styled using variables, and a section of the page demonstrating a different theme by overriding variable values.

## Exercise 4: CSS Transitions for Interactive Elements

**Goal:** Add smooth transitions to interactive elements like buttons and cards.

**Instructions:**
1. Create `transitions.html` and `transitions.css`.
2. In `transitions.html`, create:
   - A button.
   - A `div` with class `card`.
3. In `transitions.css`:
   - Style the button with a background color, padding, and border-radius.
   - Add a `transition` property to the button for `background-color` and `transform` on hover.
   - On `:hover`, change the button's `background-color` and apply a `transform: translateY(-3px);`.
   - Style the `.card` with a background, padding, and box-shadow.
   - Add a `transition` to the `.card` for `box-shadow` and `transform`.
   - On `:hover`, increase the `box-shadow` and apply a slight `transform: scale(1.02);`.

**Expected Output:** A button and a card that animate smoothly when hovered over.

## Exercise 5: Basic CSS Grid for a Blog Layout

**Goal:** Create a basic blog layout using CSS Grid with a header, main content, sidebar, and footer.

**Instructions:**
1. Create `blog-grid.html` and `blog-grid.css`.
2. In `blog-grid.html`, create the following semantic HTML5 structure:
   - `<header>`
   - `<main>`
   - `<aside>` (for sidebar)
   - `<footer>`
3. In `blog-grid.css`:
   - Make the `body` a grid container.
   - Use `grid-template-areas` to define a layout like:
     ```
     "header header"
     "main   sidebar"
     "footer footer"
     ```
   - Define `grid-template-columns` to give the `main` area more width than the `sidebar` (e.g., `2fr 1fr`).
   - Define `grid-template-rows` for appropriate heights.
   - Assign each HTML element to its respective `grid-area`.
   - Add some basic styling (background colors, padding) to each area to make them visible.

**Expected Output:** A two-column blog layout on larger screens, with a distinct header, main content, sidebar, and footer. The layout should adapt reasonably on smaller screens (e.g., sidebar moves below main content, or becomes full width).
