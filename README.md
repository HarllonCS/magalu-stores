# Magalu Stores

A simple front-end project developed to practice structural/visual layout with `<header>`, `<main>`, `<section>` and `<article>`, and elements `id` attributes, as well as applying styles using **external CSS** (`<link rel="stylesheet">`).

The page simulates the layout of an e-commerce showcase/page inspired by **Magazine Luiza**, bringing together visual blocks such as a header, navigation bar and links. The focus is educational: understanding how to group layout blocks, positioning elements with `position`, angle them with `transform: rotate()` and hidde them with `overflow` properties.

## Features

- **HTML**:
    - **Main Container (`<main>`)**: Wraps the page content and serves as the reference box for absolute positioning.
        - **`<header>`**: Top header area of the page.
        - **`<section>`**: Main content grouping.
        - **`<article>`**: Self-contained content block inside the layout.
        - **Corner Ribbon (`<span>`)**: A `"NEW SITE"` badge positioned absolutely (`position: absolute`) and rotated (`transform: rotate()`) in the top-right corner of the `<main>` container.
    - **Fixed Chat Widget (`<div>`)**: ositioned outside/below the main container using `position: fixed` in the bottom-left corner of the browser viewport, containing a `<textarea>` for user input.
- **CSS**:
    - **External CSS (`<link rel="stylesheet">`):** defined in the `<head>` of the HTML document to apply reusable rules, such as font colors.
    - **Position**: Combine `position: relative` / `position: absolute` (container badge) with `position: fixed` (floating chat widget).
    - **Transform: rotate()**: Angle the corner ribbon.
    - **Overflow**: Control clipping and stacking behavior.

## Tech Stack

- **HTML5**
- **CSS3**

## Getting Started

1. Download or clone this repository:
```bash
git clone https://github.com/HarllonCS/magalu-stores.git
```
2. Open the `index.html` file directly in any browser.

## License

This project is open-source and available for educational purposes. Consult the **[LICENSE](./LICENSE)** file for more information.

## Autor and Credits

Designed and developed by **[HarllonCS](https://github.com/HarllonCS)**.