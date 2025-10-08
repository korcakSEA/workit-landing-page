# Frontend Mentor - Workit landing page solution

This is a solution to the [Workit landing page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/workit-landing-page-2fYnyle5lu). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page

### Screenshot

![](![alt text](image.png))

### Links

- Solution URL: (https://github.com/korcakSEA/workit-landing-page.git)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties,
- Flexbox, CSS Grid
- SASS
- Mobile-first workflow

**Note: These are just examples. Delete this note and replace the list above with your own choices**

### What I learned

Major learning is positioning background-image  outside the container

```css
   .cta-content {
      background-color: $clr-purple-900;
      padding: px-to-rem(32);
      text-align: center;
      margin-top: -48px;
      position: relative;
      z-index: 999;

      @include respond-to(tablet) {
        text-align: start;
        padding: px-to-rem(48);
        margin-top: 0;

        // If you actually want the image to bleed outside the container, you can’t rely on background-position alone — you need an absolutely positioned pseudo-element.
        &::after {
          content: "";
          position: absolute;
          right: calc(4vw + 7px);
          bottom: calc(4vw - 115px);
          width: 200px;
          height: 200px;
          background: url('../../assets/images/bg-pattern-3.svg') no-repeat center/contain;
          z-index: -1;
        }
      }
   }
```



## Author

- Frontend Mentor - [@korcakSEA](https://www.frontendmentor.io/profile/korcakSEA)
