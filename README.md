# Responsive Layout Practice

A beginner-friendly frontend project for learning how HTML structure and CSS layout work together. It contains two small, responsive pages: a student information table and a card-based layout built with `div` elements, Flexbox, and CSS Grid.

## Project objectives

- Practice writing clear, semantic HTML and keeping styles in separate CSS files.
- Learn when a data table is the right choice and when flexible page-layout tools are better.
- Build mobile-first pages that adapt to phone, tablet, and desktop screens.
- Apply basic UI/UX principles such as readable text, visible focus, consistent spacing, and clear navigation.

## Technologies

- HTML5
- CSS3 (Flexbox, CSS Grid, media queries, custom properties, and `clamp()`)
- No JavaScript, external libraries, or frameworks

## Folder structure

```text
responsive-layout-practice/
├── README.md
├── table-layout/
│   ├── index.html
│   └── style.css
├── div-layout/
│   ├── index.html
│   └── style.css
└── assets/
    └── images/
        └── .gitkeep
```

The images folder is ready for optional project images. The pages do not need images to work.

## The table example

Open `table-layout/index.html` to view the student directory. HTML tables are for information that naturally belongs in rows and columns, such as a list of students.

- `<table>` contains the complete data table.
- `<thead>` groups the column-heading row.
- `<tbody>` groups the student records.
- `<tr>` creates a row.
- `<th>` creates a heading cell. `scope="col"` tells assistive technology which column the heading describes.
- `<td>` contains an ordinary data cell.
- `<caption>` gives the table a descriptive title.

The table wrapper scrolls horizontally on narrow screens instead of squeezing the text until it becomes difficult to read. The table keeps a sensible minimum width, and the wrapper is keyboard-focusable so its scroll area can also be reached without a mouse.

## The div example

Open `div-layout/index.html` to view a responsive learning-resource landing page. It uses `<div>` elements for card groupings and layout wrappers, while semantic elements such as `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>` explain the purpose of each page region.

Use a `div` when you need a neutral container and there is no more meaningful HTML element for that purpose. A `div` does not describe the meaning of its contents by itself.

## Table layout and div layout

A table is appropriate for **tabular data**: the relationships between rows and columns carry meaning. Do not use tables just to position a page; they are awkward to adapt and make less sense to assistive technology when the content is not data.

For general page layout, use semantic page elements plus CSS. Flexbox is useful for arranging items along one axis (for example, the logo and navigation links). CSS Grid is useful for arranging cards in rows and columns. Divs can group content, but CSS—not the div itself—controls where that content appears.

## Responsive web design

Responsive design lets a page adapt to the available screen space. Both pages include a viewport meta tag and use a mobile-first baseline: the default CSS is suitable for small screens, and media queries enhance the layout as more room becomes available.

The examples use flexible widths, `max-width`, relative units, and `clamp()` for fluid text sizing. The table uses a contained horizontal scroll area for its naturally wide data; the div page reflows navigation and cards so the page itself does not need horizontal scrolling. Try resizing the browser or using the responsive device toolbar in VS Code's browser preview to check phone, tablet, and desktop widths.

## CSS concepts used

- CSS custom properties (`:root` variables) keep colors and spacing consistent.
- Box sizing makes element widths easier to reason about.
- Flexbox aligns the header, navigation, and footer content.
- CSS Grid changes the number of card columns as the viewport grows.
- Media queries apply layout changes at larger breakpoints.
- `clamp()` allows font sizes to grow smoothly while retaining minimum and maximum sizes.
- Hover and keyboard-focus styles make interactive elements easier to identify.
- High-contrast text, comfortable line-height, and clear spacing improve readability.

## Run in VS Code

1. Open this project folder in VS Code.
2. Open `table-layout/index.html` or `div-layout/index.html`.
3. Use **Open with Live Server** if you have the Live Server extension, or open either HTML file directly in a browser.
4. Resize the browser window to inspect the mobile, tablet, and desktop layouts.

No package installation or build step is required.

## Expected learning outcomes

After exploring the project, you should be able to:

- Explain the basic structure of an HTML table and use it to display related data.
- Choose semantic HTML elements and use `div` as a neutral grouping element.
- Build common layouts with Flexbox and CSS Grid.
- Use media queries and flexible sizing to support different screen widths.
- Recognize the difference between scrolling wide data and preventing unwanted page-level horizontal overflow.
- Apply simple accessibility and UI/UX practices to a small web page.
