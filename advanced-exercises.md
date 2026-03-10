# Advanced CSS Exercises

These exercises challenge your understanding of advanced CSS concepts, including complex animations, responsive patterns, and performance optimization techniques.

## Exercise 1: Complex 3D Transform Animation

**Goal:** Create a 3D cube or card flip animation using CSS transforms and animations.

**Instructions:**
1. Create `3d-animation.html` and `3d-animation.css`.
2. In `3d-animation.html`, create a container for your 3D element (e.g., a `div` with class `cube-container`). Inside it, create multiple `div`s representing the faces of a cube or the front/back of a card.
3. In `3d-animation.css`:
   - Set up the `perspective` property on the parent of the 3D element to create the 3D viewing context.
   - Use `transform-style: preserve-3d;` on the 3D element itself.
   - Position each face of the cube/card using `transform: rotateX()`, `rotateY()`, and `translateZ()` to form the 3D shape.
   - Define a `@keyframes` animation that rotates the entire cube or flips the card on hover or continuously.
   - Experiment with `animation-timing-function` and `animation-duration` for smooth effects.

**Expected Output:** A visually engaging 3D animation, such as a rotating cube or a card that flips to reveal its back side.

## Exercise 2: Responsive Off-Canvas Navigation with CSS Only

**Goal:** Implement an off-canvas (slide-out) navigation menu that appears on smaller screens, using only CSS (no JavaScript).

**Instructions:**
1. Create `off-canvas.html` and `off-canvas.css`.
2. In `off-canvas.html`, create:
   - A main content area.
   - A navigation menu (`<nav>`) that should be hidden off-screen by default.
   - A 
checkbox input (`<input type="checkbox">`) and a `<label>` associated with it, which will act as the hamburger icon.
3. In `off-canvas.css`:
   - Position the navigation menu off-screen (e.g., `transform: translateX(-100%);` or `left: -width;`).
   - Style the hamburger icon (`label`) to be visible only on smaller screens using media queries.
   - Hide the actual checkbox input visually.
   - Use the `:checked` pseudo-class combined with the adjacent sibling selector (`+`) or general sibling selector (`~`) to reveal the navigation menu when the checkbox is checked.
   - Add a smooth `transition` to the navigation menu for its `transform` or `left` property.
   - Implement a media query to ensure the navigation is always visible and in its standard position on larger screens.

**Expected Output:** A hidden navigation menu that slides into view when a hamburger icon is clicked (by checking the hidden checkbox), and a standard navigation bar on larger screens.

## Exercise 3: Custom CSS Filter Effects and Blending Modes

**Goal:** Apply advanced visual effects to images or elements using CSS filters and blend modes.

**Instructions:**
1. Create `filter-blend.html` and `filter-blend.css`.
2. In `filter-blend.html`, include a few `<img>` tags and some `div` elements with background images or colors.
3. In `filter-blend.css`:
   - Apply various `filter` functions to images (e.g., `grayscale()`, `sepia()`, `blur()`, `brightness()`, `contrast()`, `hue-rotate()`, `drop-shadow()`).
   - Experiment with combining multiple filter functions on a single image.
   - Create two overlapping `div` elements, each with a different background color or image.
   - Apply different `mix-blend-mode` values (e.g., `multiply`, `screen`, `overlay`, `difference`) to the top `div` to see how it interacts with the element beneath it.
   - Explore `background-blend-mode` for blending multiple background images on a single element.

**Expected Output:** Images and elements with unique visual effects, demonstrating the power of CSS filters and blend modes.

## Exercise 4: CSS Scroll Snap for Enhanced User Experience

**Goal:** Create a scrollable section where content 
snaps precisely into place as the user scrolls.

**Instructions:**
1. Create `scroll-snap.html` and `scroll-snap.css`.
2. In `scroll-snap.html`, create a container `div` (e.g., `scroll-container`) and several child `div`s (e.g., `scroll-item`) inside it. Each `scroll-item` should have a distinct background color or content.
3. In `scroll-snap.css`:
   - Make the `scroll-container` scrollable (e.g., `overflow-y: scroll;` or `overflow-x: scroll;`).
   - Apply `scroll-snap-type: y mandatory;` (or `x mandatory;`) to the `scroll-container`.
   - Apply `scroll-snap-align: start;` (or `center`, `end;`) to each `scroll-item`.
   - Ensure each `scroll-item` has a defined height (or width for horizontal scrolling) to allow snapping.
   - Experiment with `scroll-padding` and `scroll-margin` on the container to adjust the snap position.

**Expected Output:** A scrollable section where, upon scrolling, the content automatically snaps to the start (or center/end) of each item, providing a guided scrolling experience.

## Exercise 5: CSS Grid for Complex Dashboard Layout

**Goal:** Design a complex, responsive dashboard layout using CSS Grid, including areas that span multiple rows and columns.

**Instructions:**
1. Create `dashboard-grid.html` and `dashboard-grid.css`.
2. In `dashboard-grid.html`, create a main `div` for the dashboard and several child `div`s representing different widgets or sections (e.g., `header`, `sidebar`, `main-chart`, `small-card-1`, `small-card-2`, `footer`).
3. In `dashboard-grid.css`:
   - Make the main dashboard `div` a grid container.
   - Use `grid-template-areas` to define a sophisticated layout, where some areas span multiple rows or columns. For example:
     ```
     "header header header header"
     "sidebar main-chart main-chart small-card-1"
     "sidebar main-chart main-chart small-card-2"
     "footer footer footer footer"
     ```
   - Define `grid-template-columns` and `grid-template-rows` to control the sizing of your tracks.
   - Assign each widget `div` to its corresponding `grid-area`.
   - Add `gap` between grid items.
   - Implement media queries to adjust the grid layout for different screen sizes (e.g., on smaller screens, the sidebar might move below the main content, or cards might stack).
   - Add basic styling (background colors, padding) to make the different areas distinct.

**Expected Output:** A complex, multi-panel dashboard layout that adapts gracefully to various screen sizes, showcasing the power of CSS Grid for two-dimensional layouts.
