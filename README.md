# Blog Preview Card - Frontend Mentor Solution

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

## Overview

### The challenge

Users should be able to:

- See hover states for all interactive elements on the page

### Screenshot

![Design preview](preview.jpg)

### Links

- Solution URL: [Add your repository URL here]
- Live Site URL: [Add your GitHub Pages or Vercel URL here]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (Variables)
- Flexbox
- Google Fonts (Figtree)

### What I learned

This project was great for consolidating my knowledge of HTML structure and CSS styling.

Some key takeaways from this challenge:

1. **CSS Variables:** I practiced using `:root` to manage colors, making the code cleaner and easier to maintain.
   
   ```css
   :root {
       --yellow: hsl(47, 88%, 63%);
       --gray-950: hsl(0, 0%, 7%);
   }

2. **Font Shorthand properties:** I learned the importance of declaring the font size when using the font shorthand, or using font-family specifically to avoid issues with fonts not loading.

3.**Box Shadows:** I learned how to create a "solid" shadow effect (Neo-Brutalism style) by setting the blur radius to 0.
   
   ```css
   .card {
        box-shadow: 8px 8px 0px 0px var(--gray-950);
   }
  ```


Author

    Frontend Mentor - @rossydDev

    GitHub - rossydDev