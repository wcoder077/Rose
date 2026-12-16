# Rose

An animated 3D rose that grows and blooms in the browser, made with plain HTML, CSS and JavaScript.

**Live demo:** <https://rose-eight-rouge.vercel.app>

**Screenshot:** _TODO: add an image here_

## The idea

A small greeting page: the visitor presses a button and a rose grows on the screen. All the 3D and animation is plain CSS and JavaScript, without any library.

## Features

- Start card with a loading bar and a button
- The stem grows, then the leaves and petals open
- 49 petals in 7 layers, placed in 3D by JavaScript
- The rose turns slowly after it blooms
- Falling petals with random size, colour and path
- Smaller layout for phones and low screens

## Tech stack

- HTML
- CSS: 3D transforms, custom properties, transitions, keyframes
- JavaScript (no framework, no build step)
- Google Fonts

## How to run

```bash
git clone https://github.com/wcoder077/Rose.git
cd Rose
```

Then open `index.html` in your browser.

## Environment variables

None.

## Project structure

```text
index.html    Page structure
style.css     Rose, card and animations
script.js     Creates petals and controls the order of the animation
```

## How it works

`script.js` creates each petal and gives it CSS variables such as `--angle`, `--curl` and `--delay`. `style.css` uses these variables in one shared `transform` rule, so every petal opens in its own direction and at its own time.

## Status and roadmap

The animation is complete from start to end.

Ideas for later:

- [ ] Respect `prefers-reduced-motion` for people who do not want animation
- [ ] Make the name on the card easy to change
