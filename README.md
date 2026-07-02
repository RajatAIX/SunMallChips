Live Demo:
[https://your-frontend-url.con](https://sun-mall-chips.vercel.app/)

# 🥔 SunMall Chips Landing Page

A modern product landing page inspired by a chips brand UI, built using **HTML5**, **SCSS**, **CSS Flexbox**, and **CSS Positioning**. This project was created as part of a frontend assignment to improve layout-building skills by recreating a real-world design as closely as possible.

---

# 📌 Assignment Objective

The objective of this assignment was to recreate the given UI design using:

- CSS Flexbox
- `position: relative`
- `position: absolute`

The focus was not only on matching the design but also on understanding how real-world layouts are structured and built.

---

# 🚀 Technologies Used

- HTML5
- SCSS
- CSS3
- CSS Flexbox
- CSS Positioning
- Remix Icons
- Font Awesome

---

# 📚 What I Learned

This project gave me a better understanding of how professional landing pages are designed.

Before writing any CSS, I first analyzed the entire UI and divided it into smaller sections like Navbar, Hero, Product Showcase, Feature Section, and Product Slider. This made the design much easier to build and manage.

During this project, I improved my understanding of:

- CSS Flexbox for layout creation
- Relative and Absolute Positioning
- Layering multiple elements
- Using pseudo-elements (`::before` and `::after`)
- SCSS nesting
- Reusable SCSS mixins
- UI spacing and alignment
- Organizing large stylesheets
- Researching UI assets and references

---

# 🎨 SCSS Usage

Instead of writing everything in a single CSS file, I used **SCSS** to keep the code clean and reusable.

The project uses a common SCSS structure with reusable mixins and base styles.

```text
SCSS
│
├── base
│   ├── _reset.scss
│   └── _typography.scss
│
├── abstracts
│   └── _mixins.scss
│
└── style.scss
```

### SCSS features used

- Nesting
- `@use`
- Reusable Mixins
- Organized partial files
- Cleaner and maintainable code

Using mixins reduced repetitive code for:

- Flexbox
- Width & Height
- Circle shapes
- Object Fit
- Absolute Positioning

---

# 🛠️ Design Process

Before starting the styling, I carefully studied the reference UI and divided it into smaller components.

```text
Landing Page
│
├── Navbar
├── Hero Left Section
├── Hero Center Product
├── Hero Right Features
└── Product Slider
```

After creating the HTML structure, I completed each section one by one instead of styling the whole page together. This made debugging much easier.

---

# 🔍 Research Process

Before asking for help, I followed a proper workflow.

1. Tried solving the problem myself.
2. Compared my design with the reference.
3. Searched on Google whenever I got stuck.
4. Used ChatGPT to understand difficult CSS concepts.
5. Collected icons and images from free resources.
6. Improved the layout step by step after testing.

This process improved both my research and debugging skills.

---

# 💡 Challenges Faced

Building this landing page had several interesting challenges.

### 1. Hero Section Layout

The hero section contains three major parts:

- Left Content
- Center Product Image
- Right Feature List

Positioning the product image exactly in the center while keeping both side sections aligned was the biggest challenge.

I solved this using:

- `display: flex`
- `position: relative`
- `position: absolute`
- `transform: translate()`

---

### 2. Product Image Layering

The product packet overlaps the circular background.

To achieve this effect, I used:

- Absolute positioning
- Radial gradients
- Layer ordering

This helped me understand how multiple elements can be layered together.

---

### 3. Feature Connector Lines

The feature icons on the right side are connected using dotted vertical lines.

Instead of adding extra HTML elements, I created them using:

- `::after`
- `repeating-linear-gradient()`

This made the HTML cleaner and taught me how pseudo-elements can be used for decorative UI.

---

### 4. Product Cards

Initially, the product cards had several alignment problems.

Some issues included:

- Image size overflow
- Uneven spacing
- Text alignment
- Button positioning

These were fixed using:

- Flexbox
- Image container sizing
- Gap
- Padding
- Proper flex ratios

---

### 5. Navbar Layout

The navigation bar contains:

- Logo
- Navigation links
- Search box
- Cart icon
- Notification badge

Maintaining equal spacing between all these elements helped me improve my understanding of Flexbox alignment.

---

### 6. SCSS Organization

Initially, styling everything inside one file became difficult.

Later, I organized the project using SCSS partials and reusable mixins, which made the code much cleaner and easier to maintain.

---

# ✨ Features

- Modern Landing Page UI
- Responsive Flexbox Layout
- Hero Product Showcase
- Decorative Background Effects
- Feature Cards
- Product Slider Section
- Reusable SCSS Mixins
- CSS Positioning
- Pseudo-elements
- Clean Folder Structure

---

# 📈 Skills Improved

This project helped me improve:

- HTML Structure
- CSS Flexbox
- CSS Positioning
- SCSS
- UI Analysis
- Layout Planning
- Code Organization
- Debugging
- Problem Solving
- Research Skills

---

# 🚀 Future Improvements

In the future, I would like to add:

- Responsive Design
- Product Slider Functionality
- Hover Animations
- Better Typography
- CSS Animations
- Accessibility Improvements
- Mobile Navigation

---

# 📖 Conclusion

This project helped me understand how modern product landing pages are built.

Instead of directly writing CSS, I first analyzed the layout, divided it into smaller sections, and then built each section step by step. This improved my frontend thinking process and made debugging much easier.

The biggest learning from this project was understanding where to use Flexbox, where Positioning works better, how SCSS helps organize large stylesheets, and how small UI details like gradients, pseudo-elements, spacing, and layering make a design look professional.

Overall, this assignment strengthened my understanding of HTML, CSS Flexbox, CSS Positioning, SCSS, and real-world frontend layout development.