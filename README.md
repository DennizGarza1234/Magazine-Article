````markdown
# Fluid Typography Magazine Editorial

## Project Overview

This project demonstrates a modern, responsive typographic system for a magazine-style web article using semantic HTML5 and modern CSS. The goal is to create a reading experience that remains comfortable and accessible across different screen sizes without relying on numerous media queries.

The design uses CSS Custom Properties (variables), `clamp()` for fluid typography, character-based line lengths (`ch`), and modern CSS features such as `text-box: trim-both` to improve visual alignment.

This project was completed as part of a Design Technologist assignment focused on responsive typography and accessibility.

---

## Features

- Semantic HTML5 structure
- Responsive typography using CSS Custom Properties
- Fluid font scaling with `clamp()`
- Accessible scaling using both `rem` and `vw`
- Optimal reading measure using `70ch`
- Drop cap styling
- Responsive spacing system
- Light/Dark color scheme support
- Modern CSS without unnecessary media queries
- Optical heading trimming with `text-box: trim-both`

---

## Technologies Used

- HTML5
- CSS3
- CSS Custom Properties (Variables)
- CSS `clamp()`
- CSS `ch` units
- Modern CSS typography features

---

## Project Structure

```
project-folder/
│
├── index.html
├── style.css
└── README.md
```

---

## How to Run the Project

### Option 1 (Recommended)

1. Clone or download the repository.
2. Open the project folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html`.
5. Select **Open with Live Server**.
6. The project will automatically open in your default web browser.

### Option 2

Simply open `index.html` in any modern web browser such as:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

---

## Accessibility

The typography system follows modern accessibility recommendations.

- Uses `rem` units so browser zoom works correctly.
- Combines `rem` and `vw` inside `clamp()` for fluid scaling.
- Preserves browser default font sizing.
- Limits paragraph width to approximately 70 characters using `ch` units for improved readability.

---

## AI Assistance

This project was developed with assistance from **ChatGPT (OpenAI)**.

The AI was used to help generate the initial CSS typography system, recommend modern responsive CSS practices, and explain how to satisfy the assignment requirements. All generated code was reviewed, verified, and integrated into the final project.

### Example Prompt

> Generate a modern CSS stylesheet for a semantic HTML5 magazine article. Create a responsive typography system using CSS Custom Properties on `:root`. Use `clamp()` with both `rem` and `vw` units for fluid scaling. Constrain the body text to approximately 65–75 characters using the `ch` unit. Apply `text-box: trim-both cap alphabetic` (with appropriate fallbacks) to the article category, title, and drop cap. Avoid unnecessary media queries, preserve browser default font sizing, and produce clean, well-commented CSS.

The generated code was then manually reviewed to ensure it met the assignment requirements, including:

- Fluid typography verification
- Browser zoom compatibility
- Reading measure validation
- Accessibility compliance
- Semantic HTML integration

---

## Assignment Requirements Met

- Semantic HTML5
- CSS Variables
- Fluid typography using `clamp()`
- Mixed `rem` and `vw` scaling
- Reading measure using `ch`
- Optical heading trimming
- Accessible typography
- Minimal media queries
- Human verification of generated code

---

## Author

Denniz Garza

````
