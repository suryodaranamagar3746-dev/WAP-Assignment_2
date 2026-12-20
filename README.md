# Personal Portfolio Website

A simple, responsive personal portfolio webpage built using **semantic HTML5** and **external CSS3** as a web development lab project.

**Author:** Suryoda Rana Magar\
**Program:** B.E. Computer Engineering\
**Institution:** Advance College of Engineering and Management

---

## Project Structure

```text
Portfolio/
├── profile.html        # Webpage structure and content
├── style.css         # External stylesheet for layout and design
├── images/
│   └── Profile.png   # Profile photo used in the About section
└── README.md         # Project documentation
```

---

## What Was Built (Section by Section)

| Section | ID / Hook | What It Does |
| :--- | :--- | :--- |
| **Header & Nav** | `#top`, `<nav>` | Displays name, short tagline, and Flexbox navigation links that jump to each section. |
| **About Me** | `#about`, `.profile-photo` | Shows a circular profile image, a short bio, and an external link to MDN Web Docs (`target="_blank" rel="noopener"`). |
| **Education** | `#education`, `<table>` | Displays academic history in a structured table with `<thead>`, `<tbody>`, styled headers, and borders. |
| **Interests & Goals** | `#interests`, `.lists-grid`, `.list-box` | Uses a responsive two-column Flexbox layout to show an unordered list (`<ul>`) of hobbies beside an ordered list (`<ol>`) of semester goals. |
| **Contact Form** | `#contact`, `<form>` | Includes validated inputs for name, email, 10-digit phone number (`pattern="[0-9]{10}"`), radio buttons, a dropdown (`<select>`), checkboxes, a message box, and a submit button. |
| **Footer** | `<footer>` | Shows copyright info and a "Back to top" anchor link pointing to `#top`. |

---

## Key HTML & CSS Concepts Demonstrated

* **Semantic HTML5:** Used `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<fieldset>`, and `<legend>` for clean document structure.
* **Accessibility & Validation:** Connected every form input to a matching `<label for="...">`, added `alt` text to the image, and used native HTML attributes like `required`, `maxlength`, and `pattern`.
* **CSS Box Model & Reset:** Applied `box-sizing: border-box` globally with consistent margins, padding, borders, and rounded corners.
* **Responsive Flexbox Layout:** Used `display: flex` with `flex-wrap: wrap` for the navigation bar and the side-by-side Interests & Goals cards.
* **Visual Polish & Interactivity:** Added hover lift/shadow transitions on section cards, focus outlines on form fields, a circular avatar (`border-radius: 50%` + `object-fit: cover`), and hover states on navigation links and the submit button.

---

## How to Run Locally

1. Download or clone this project folder.
2. Keep `profile.html`, `style.css`, and `images/Profile.png` in the same folder structure shown above.
3. Open **`profile.html`** in any modern web browser (no server or extra setup needed).

---

## Notes & Next Steps

* The contact form uses `action="#"` for demonstration purposes (it does not send data to a backend server yet).
* `style.css` includes `.inline-group` and `.inline-option` helper classes ready to be applied to the radio buttons and checkboxes in `profile.html` to align them horizontally.
