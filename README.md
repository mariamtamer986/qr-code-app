# Frontend Mentor - QR code component solution

This is my solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

A simple card component showing a QR code, a heading and a short description, centered on the page. The footer sits at the bottom of the screen.

### Screenshot

![Screenshot of the QR code component](./images/image.png)

### Links

- Solution URL: [Github repo](https://github.com/mariamtamer986/qr-code-app)
- Live Site URL: [Live site URL](https://mariamtamer986.github.io/qr-code-app/)

## My process

I started with the HTML structure: one card holding the image, heading and paragraph, plus a footer for the attribution. Then I styled the card and worked on centering it on the page, testing at different screen sizes as I went.

### Built with

- Semantic HTML5 markup
- CSS custom styling
- Flexbox
- [Outfit](https://fonts.google.com/specimen/Outfit) font from Google Fonts

### What I learned

This was one of my first projects, and I learned a lot from debugging:

- **The `border` shorthand needs a style.** Writing only a width (like `10px`) draws nothing, because the browser doesn't know what kind of line to draw.
- **`width: 100%` plus padding can overflow.** Padding is added on top of the width, so the element can end up wider than its container. Browser DevTools showed me where the padding went.
- **Flexbox lines items up in a row by default.** When I made the body a flex container, my footer appeared next to the card until I changed the direction.
- **Percentage heights depend on the parent.** `height: 100%` on the body didn't fill the screen, because its parent had no height set. The `vh` unit sizes things relative to the browser window instead.
- **The viewport meta tag and viewport units are different things.** The meta tag controls how phones display the page. Units like `vh` are for sizing elements.
- **Soft shadows need a blur value and a transparent color.** Without a blur, `box-shadow` has hard edges, and `rgba()` lets the background show through:

```css
box-shadow: 5px 5px 50px rgba(31, 49, 79, 0.2);
```

- **A number without a unit makes CSS ignore the whole line.** In DevTools, an invalid line shows up crossed out.
- **Auto margins take free space before `justify-content` does.** That's how I placed the footer at the bottom while keeping the card centered.
- **`align-items: center` and `text-align: center` do different jobs.** The first centers an element's box. The second centers the lines of text inside it.

### Continued development

Things I want to practice in future projects:

- Using relative units like `rem` instead of pixels for font sizes and spacing
- Making layouts that still look good on very short screens
- Using browser DevTools to inspect the box model whenever something looks off

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org): my main reference for CSS properties, units and the box model.
- [CSS-Tricks: A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/): a visual guide that helped me understand flex containers, directions and alignment.

## Author

- GitHub: [mariamtamer986](https://github.com/mariamtamer986)
- Frontend Mentor: [@mariamtamer986](https://www.frontendmentor.io/profile/mariamtamer986)