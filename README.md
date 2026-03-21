# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshots

![Screenshot (Desktop)](./screenshot-desktop.png)
![Screenshot (Mobile)](./screenshot-mobile.png)

### Links

- Solution URL: [https://github.com/metchadou/product-preview-card-component](https://github.com/metchadou/product-preview-card-component)
- Live Site URL: [https://metchadou.github.io/product-preview-card-component](https://metchadou.github.io/product-preview-card-component)

## My process

### Built with

- Semantic HTML5 markup
- Flexbox
- Mobile-first workflow

### What I learned

I ran into the art direction problem and learned how to use responsive images in HTML to solve it:

```html
  <picture class="card__media">
    <source media="(min-width: 37.5em)" srcset="./images/image-product-desktop.jpg">
    <source media="(max-width: 37.49em)" srcset="./images/image-product-mobile.jpg">
    <img src="./images/image-product-desktop.jpg" alt="Gabrielle Chanel perfume bottle placed on a light surface with green leave">
  </picture>
```

### Useful resources

- [Using responsive images in HTML](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images) - This MDN article helped me understand and solve the problem where I had to serve different cropped images for deskptop and for mobile using HTML only.
- [HTML Responsive Images Guide](https://css-tricks.com/a-guide-to-the-responsive-images-syntax-in-html/) - Another amazing article which helped me understand HTML responsive images better.

## Author

- Frontend Mentor - [@metchadou](https://www.frontendmentor.io/profile/metchadou)