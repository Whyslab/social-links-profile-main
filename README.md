# Frontend Mentor — Social links profile

[![Live demo](https://img.shields.io/badge/live%20demo-online-2ea44f?style=flat-square)](https://whyslab.github.io/social-links-profile-main/)
![HTML5](https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css3&logoColor=white)

My solution to the [social links profile challenge](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ) on Frontend Mentor.

**[▶ View it live](https://whyslab.github.io/social-links-profile-main/)**

![The finished social links profile card](./screenshot.png)

## The challenge

Build a dark-theme profile card — avatar, name, location, bio — above a stack of full-width social links, each with its own hover state.

## Built with

- Semantic HTML5 — the links are a `<ul>` inside a labelled `<nav>`
- CSS flexbox with `gap` for the link stack
- CSS custom properties for the palette
- Explicit `:focus-visible` states
- Google Fonts (Inter)

## What I learned

The bug worth recording here is the one I only found when I went back to this card later. The font was linked like this:

```html
<link href="https://fonts.google.com/specimen/Inter" rel="stylesheet" />
```

That URL is the *human-facing page* for the font on Google's site, not the stylesheet endpoint. The browser fetched an HTML document, failed to parse it as CSS, and silently fell back to Arial — no console error, no visible breakage, just the wrong typeface. The working link points at the CSS API instead:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap" rel="stylesheet">
```

The takeaway: when a font "doesn't apply", check what the stylesheet request actually returned before touching `font-family`.

I also stopped spacing the links with `margin-bottom` on each item and used `gap` on the flex container — one declaration instead of a rule plus a `:last-child` exception.

## Going back over it

The links are a list of links, so they are marked up as one now — a `<ul>` inside a `<nav aria-label="Social links">` rather than five `<a>`s in a `<div>`. A screen reader announces "list, 5 items" instead of dropping the user into an undifferentiated run of links.

Each link also has an explicit `:focus-visible` ring. Previously only the hover state was styled, which meant a keyboard user tabbing through the card had no idea where they were.

Two smaller things: `.location` carried a fixed `height: 15px`, which would have clipped a longer location outright, and `.name` had `padding: auto` — not a real value, silently ignored by every browser.

## Links

- Live demo: https://whyslab.github.io/social-links-profile-main/
- Challenge: https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ
