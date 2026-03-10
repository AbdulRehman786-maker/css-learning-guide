# Beginner CSS Exercises

These exercises are designed to help you practice the fundamental concepts of CSS. Work through them to solidify your understanding of selectors, the box model, and basic styling.

## Exercise 1: Basic Styling and Element Selectors

**Goal:** Apply basic styles to HTML elements using element selectors.

**Instructions:**
1. Create an `index.html` file and a `style.css` file in the same directory.
2. Link `style.css` to `index.html`.
3. In `index.html`, add:
   - An `<h1>` tag with the text "My First Styled Page"
   - Three `<p>` tags with some dummy text.
   - A `<footer>` tag with the text "&copy; 2023 CSS Learner"
4. In `style.css`:
   - Set the `background-color` of the `body` to a light gray (e.g., `#f0f0f0`).
   - Set the `color` of all `<h1>` tags to a dark blue (e.g., `#2c3e50`).
   - Set the `font-family` of all `<p>` tags to `Arial, sans-serif` and their `font-size` to `16px`.
   - Center the text of the `<footer>` and set its `color` to a darker gray (e.g., `#7f8c8d`).

**Expected Output:** A web page with a light gray background, a dark blue heading, Arial paragraphs, and a centered gray footer.

## Exercise 2: Class and ID Selectors

**Goal:** Use class and ID selectors to apply specific styles.

**Instructions:**
1. Continue with your `index.html` and `style.css` from Exercise 1.
2. In `index.html`:
   - Add a `div` with the `id="main-content"` around your paragraphs.
   - Add a `class="highlight"` to one of your `<p>` tags.
   - Add a `class="important"` to another `<p>` tag.
3. In `style.css`:
   - Give the `#main-content` div a `border` of `1px solid #ccc` and `padding` of `20px`.
   - Style the `.highlight` class with a `background-color` of `yellow` and `font-weight` of `bold`.
   - Style the `.important` class with `color: red` and `font-style: italic`.

**Expected Output:** The main content area should have a border and padding. One paragraph should be highlighted yellow and bold, another red and italic.

## Exercise 3: The Box Model - Padding, Border, Margin

**Goal:** Understand and apply padding, border, and margin properties.

**Instructions:**
1. Create a new `box-model.html` file and `box-model.css` file.
2. Link `box-model.css` to `box-model.html`.
3. In `box-model.html`, create three `div` elements with the class `box`.
4. In `box-model.css`:
   - Give all `.box` elements a `width` of `150px`, `height` of `150px`, and `background-color` of `lightblue`.
   - For the first `.box`:
     - Add `padding: 20px;`
     - Add `border: 5px solid blue;`
     - Add `margin: 10px;`
   - For the second `.box`:
     - Add `padding: 10px 30px;` (top/bottom 10px, left/right 30px)
     - Add `border: 3px dashed green;`
     - Add `margin: 20px auto;` (top/bottom 20px, left/right auto for centering)
   - For the third `.box`:
     - Add `padding: 15px;`
     - Add `border: 2px dotted purple;`
     - Add `margin-top: 50px;`

**Expected Output:** Three boxes with different padding, border styles, and margins, demonstrating how each property affects the element's size and spacing.

## Exercise 4: Basic Flexbox Layout

**Goal:** Create a simple one-dimensional layout using Flexbox.

**Instructions:**
1. Create a new `flexbox.html` file and `flexbox.css` file.
2. Link `flexbox.css` to `flexbox.html`.
3. In `flexbox.html`, create a `div` with the class `flex-container` and inside it, add three `div` elements with the class `flex-item` (e.g., with text "Item 1", "Item 2", "Item 3").
4. In `flexbox.css`:
   - Make `.flex-container` a flex container using `display: flex;`.
   - Set `justify-content: space-around;` for `.flex-container`.
   - Set `align-items: center;` for `.flex-container`.
   - Give `.flex-item` a `background-color` of `tomato`, `padding` of `20px`, and `color` of `white`.

**Expected Output:** Three items horizontally spaced with equal space around them, and vertically centered within their container.

## Exercise 5: Basic Grid Layout

**Goal:** Create a simple two-dimensional layout using CSS Grid.

**Instructions:**
1. Create a new `grid.html` file and `grid.css` file.
2. Link `grid.css` to `grid.html`.
3. In `grid.html`, create a `div` with the class `grid-container` and inside it, add six `div` elements with the class `grid-item` (e.g., with text "Cell 1" to "Cell 6").
4. In `grid.css`:
   - Make `.grid-container` a grid container using `display: grid;`.
   - Define `grid-template-columns: repeat(3, 1fr);` for `.grid-container` (3 equal columns).
   - Set `gap: 10px;` for `.grid-container`.
   - Give `.grid-item` a `background-color` of `lightgreen`, `padding` of `20px`, and `text-align` of `center`.

**Expected Output:** Six items arranged in a 3-column, 2-row grid with 10px gaps between them.
