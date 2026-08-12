# The Architect — Responsive Frontend Interface

A responsive frontend interface built using **HTML5, CSS3, and Vanilla JavaScript**.

This project focuses on semantic HTML, mobile-first responsive design, CSS Grid, Flexbox, fluid typography, accessibility, and basic JavaScript interactivity.

---

## 📌 Project Overview

**The Architect** is a responsive landing page designed around the concept of digital craftsmanship.

The project demonstrates how a modern frontend interface can be structured using semantic HTML, styled with responsive CSS, and enhanced with JavaScript without using a frontend framework.

The interface is designed to work across:

- 📱 Mobile
- 📱 Tablet
- 💻 Desktop

---

## ✨ Features

- Responsive mobile-first design
- Semantic HTML5 structure
- Responsive navigation
- Mobile hamburger menu
- Interactive mobile navigation
- CSS Grid
- Flexbox
- CSS custom properties
- Fluid typography using `clamp()`
- Responsive project cards
- Hover effects
- Smooth scrolling
- Keyboard focus states
- Accessibility attributes
- Reduced-motion support
- Responsive layouts at `768px` and `1024px`

---

## 🛠️ Technologies Used

- **HTML5**
- **CSS3**
- **Vanilla JavaScript**

No frontend framework or external UI library is required.

---

## 📁 Project Structure

```text
Project-1-Responsive-Frontend/
│
├── index.html
├── README.md
├── DOCUMENTATION.md
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── assets/
    └── screenshots/
```

---

## 🧱 Page Sections

The website contains the following main sections:

### Hero

Introduces the website with the main message:

> **You Are The Architect.**

Includes a call-to-action button that takes users to the Work section.

### About

Introduces the design philosophy behind the project.

### Work

Contains three responsive project cards:

- Digital Architecture
- Mobile Experience
- Future Systems

### Contact

Provides a call-to-action for getting in touch.

### Footer

Contains the website copyright information.

---

## 📱 Responsive Design

The project follows a mobile-first approach.

### Mobile

The default layout is designed for smaller screens.

- Hamburger navigation is displayed
- Navigation links are hidden
- Project cards use one column
- Typography scales responsively

### Tablet — 768px+

At 768px:

- Hamburger menu disappears
- Desktop navigation appears
- Project cards use two columns

### Desktop — 1024px+

At 1024px:

- Project cards use three columns
- Larger spacing is applied
- Project card hover effects are enabled

---

## 🎨 CSS Techniques

The project uses modern CSS techniques including:

### CSS Variables

```css
:root {
    --mocha: #a08a76;
    --blue: #a0d4e0;
    --grey: #f2f0ea;
    --dark: #302820;
    --white: #ffffff;
}
```

### Flexbox

Used primarily for the navigation layout.

### CSS Grid

Used for the responsive project card layout.

```css
.work-grid {
    display: grid;
    grid-template-columns: 1fr;
}
```

At larger screen sizes, the grid changes to two and three columns.

### Fluid Typography

The project uses `clamp()` to make headings responsive.

```css
.hero h1 {
    font-size: clamp(2.5rem, 10vw, 6rem);
}
```

---

## ⚙️ JavaScript Functionality

Vanilla JavaScript is used for the mobile navigation.

The menu supports:

- Opening the navigation
- Closing the navigation
- Changing the menu icon
- Updating `aria-expanded`
- Updating the menu button label
- Closing the menu after clicking a navigation link

### Navigation Flow

```text
☰
 ↓
User clicks menu
 ↓
Navigation opens
 ↓
✕
```

When the user closes the menu:

```text
✕
 ↓
Navigation closes
 ↓
☰
```

---

## ♿ Accessibility

Accessibility has been considered throughout the project.

The navigation button includes:

- `aria-label="Open navigation menu"`
- `aria-expanded="false"`
- `aria-controls="primary-navigation"`

The project also includes:

- Semantic HTML5 elements
- Keyboard-friendly navigation
- Visible focus states
- Accessible navigation state
- Reduced-motion support

---

## 🧪 Testing

The project should be tested at multiple viewport sizes.

### Mobile — 375px

Check:

- [ ] Navigation menu
- [ ] Hero section
- [ ] Project cards
- [ ] Buttons and links
- [ ] No horizontal scrolling

### Tablet — 768px

Check:

- [ ] Desktop navigation
- [ ] Two-column project layout
- [ ] Responsive spacing

### Desktop — 1024px+

Check:

- [ ] Desktop navigation
- [ ] Three-column project layout
- [ ] Hover effects
- [ ] Overall alignment

### Keyboard

Check navigation using:

- `TAB`
- `SHIFT + TAB`
- `ENTER`

---

## 📸 Screenshots

Screenshots can be stored inside:

```text
assets/screenshots/
```

Recommended screenshots:

```text
assets/screenshots/
│
├── desktop.png
├── tablet.png
└── mobile.png
```

---

## 🚀 How to Run

### Using VS Code Live Server

1. Clone or download the repository.
2. Open the project in Visual Studio Code.
3. Open `index.html`.
4. Right-click `index.html`.
5. Select **Open with Live Server**.
6. The website will open in your browser.

### Directly in Browser

You can also open:

```text
index.html
```

directly in a web browser.

---

## 📋 Submission Checklist

- [ ] Code is working properly
- [ ] Project files are complete
- [ ] GitHub repository created
- [ ] README file added
- [ ] Documentation prepared
- [ ] Responsive layouts tested
- [ ] Mobile navigation tested
- [ ] Final project reviewed

---

## 📚 Documentation

Detailed technical documentation is available in:

```text
DOCUMENTATION.md
```

The documentation covers:

- Project objectives
- Technologies
- Project structure
- HTML structure
- CSS implementation
- Responsive design
- JavaScript logic
- Accessibility
- Testing
- Performance considerations
- Future improvements

---

## 🔮 Future Improvements

Possible future improvements include:

- Add real project images
- Add individual project pages
- Add a working contact form
- Add form validation
- Add social media links
- Add additional projects
- Optimize images
- Deploy the website
- Add SEO metadata
- Add Open Graph metadata
- Perform additional Lighthouse testing

---

## 👨‍💻 Author

**Sarib Shahid**

Computer Science Student

Interested in:

- Backend Development
- Web Development
- Mobile Development
- AI-powered Applications

---

## 📌 Project Status

| | |
|---|---|
| **Project** | The Architect — Responsive Frontend Interface |
| **Status** | Completed ✅ |
| **Version** | 1.0 |
| **Technologies** | HTML5 · CSS3 · Vanilla JavaScript |
| **Design** | Mobile-First |
| **Responsive** | Yes |
| **Accessibility Considerations** | Yes |

---

## Final GitHub Structure

```text
📁 Project-1-Responsive-Frontend
│
├── 📄 index.html
├── 📄 README.md
├── 📄 DOCUMENTATION.pdf
│
├── 📁 css
│   └── 📄 style.css
│
├── 📁 js
│   └── 📄 script.js
│
└── 📁 assets
    └── 📁 screenshots
        ├── desktop.png
        ├── tablet.png
        └── mobile.png
```