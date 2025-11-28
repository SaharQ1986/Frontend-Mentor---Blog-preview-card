# Frontend Mentor - Blog preview card

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## 🧠 Overview

### 🔹 The Challenge

Users should be able to:

- See a responsive blog preview card on mobile and desktop
- View hover states for interactive elements
- See rounded image corners and correctly aligned card layout
- Read the text clearly with proper spacing and typography

### Screenshot

![](assets/images/mobile-design.jpg)

### Links

- Solution URL: [solution URL ](https://github.com/SaharQ1986/Frontend-Mentor---Blog-preview-card.git)
- Live Site URL: [live site URL ](https://beautiful-sunflower-a2c882.netlify.app/)

## My process

### Mobile:

- Single-column layout
- Card centered with fixed width (320px)
- Image full-width with rounded corners

### Desktop:

- Slight increase in spacing and card width
- Hover state on the heading (cursor: pointer, color change)
- Centered layout with even paddings

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid

### What I learned

During this challenge, I improved understanding of:

- How to properly clip SVG images using a wrapper + overflow: hidden
- Creating a card layout that stays centered on any screen size
- Using Flexbox for small UI components
- Managing consistent spacing with a mobile-first approach

To see how you can add code snippets, see below:

```css
@media (min-width: 750px) {
  .card {
    width: 400px;
    height: 600px;
  }
  .card .poster {
    display: block;
    border-radius: 15px;
    overflow: hidden;
    margin: 10px;
  }
  .poster img {
    width: 100%;
    height: auto;
    display: block;
  }
  .card-details h2 {
    font-size: 26px;
    transition: all 200ms;
  }
  .card-details h2:hover {
    color: var(--clr-yellow);
    cursor: pointer;
  }
}
```

## Author

- Frontend Mentor - [@SaharQ1986](https://www.frontendmentor.io/profile/SaharQ1986)

## Acknowledgments

Design concept inspired by [Frontend Mentor](https://www.frontendmentor.io/).
