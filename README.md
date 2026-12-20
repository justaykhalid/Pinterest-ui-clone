# Pinterest UI Clone

A Pinterest-inspired image discovery interface built with **HTML, CSS, and JavaScript**. This project recreates the visual experience of browsing an image feed, featuring a masonry-style layout with randomly selected images and varying image dimensions.

## Preview

[LIVE LINK](https://justaykhalid.github.io/Pinterest-ui-clone/).

## Features

- **Masonry-Style Layout:** A Pinterest-inspired grid that displays images in two columns.
- **Random Image Generation:** Dynamically generates 1,000 image cards using JavaScript.
- **Variable Image Dimensions:** Randomly assigns square and portrait image layouts to create a varied visual feed.
- **Dynamic DOM Manipulation:** Creates and inserts image cards directly into the document using JavaScript.
- **Image Attribution:** Includes photographer information and image source credits.
- **Navigation Interface:** Includes a header, inbox icon, category selector, and fixed bottom navigation.
- **Font Awesome SVG Icons:** Uses SVG icons for the interface elements.

## Technologies Used

- **HTML5** – Semantic page structure.
- **CSS3** – Layout, styling, positioning, and responsive image presentation.
- **JavaScript (Vanilla JS)** – Random image selection, DOM manipulation, and dynamic card generation.
- **Picsum Photos** – Source of randomly selected images.
- **Font Awesome** – SVG icons.

## How It Works

The image feed is generated dynamically using JavaScript.

1. Images are stored in separate arrays for square and portrait dimensions.
2. A random function selects the image dimension.
3. Another function selects a random image from the corresponding array.
4. JavaScript creates an image card and assigns the appropriate CSS class.
5. The generated card is appended to the image grid.

This process repeats to populate the feed with 1,000 image cards.

## Project Structure

```text
Pinterest-Clone/
│
├── index.html
├── style.css
├── index.js
├── image/
│   └── preview.png
│
└── README.md
```

## Getting Started

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project folder:

   ```bash
   cd Pinterest-Clone
   ```

3. Open `index.html` in your browser.

Alternatively, use the **Live Server** extension in VS Code.

## What I Learned



## Credits

- Images provided by [Picsum Photos](https://picsum.photos/).
- Icons provided by [Font Awesome](https://fontawesome.com/).

---

**Note:** This is an educational frontend project inspired by Pinterest. It is not affiliated with or an official Pinterest product.

Built as part of my frontend development journey.