# X Clone

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black)

## Short description

A static front-end clone of X (formerly Twitter), rebuilding the home feed layout, left-hand navigation sidebar, and post composer purely with HTML and Tailwind CSS.

## Technologies

HTML5, Tailwind CSS, PostCSS, JavaScript

## Features

- A left-hand navigation sidebar with icons for Home, Explore, Notifications, Messages, Bookmarks, Profile, and more, matching the real platform's layout
- A "For You" / "Following" tab switcher at the top of the feed
- A responsive layout that collapses the sidebar to icons only on smaller screens and expands with labels on larger ones
- Styling built entirely with Tailwind's utility classes, compiled through PostCSS

## The process

This was a layout-recreation exercise: matching an existing, well-known UI closely using Tailwind CSS utility classes instead of custom CSS. The responsive sidebar (icon-only on mobile, icons plus labels on desktop) was the trickiest part, since it meant conditionally showing and hiding label text at different breakpoints while keeping the icons aligned.

## What I learned

- Recreating a complex, familiar UI closely using utility-first CSS
- Setting up a Tailwind CSS build pipeline with PostCSS to compile styles to a static output file
- Building responsive layouts with Tailwind's breakpoint prefixes instead of custom media queries
- Structuring deeply nested layout markup in a way that stays readable

## How it can be improved

- Add real interactivity (posting, liking, following) instead of a static layout
- Break the single large HTML file into reusable templates or components
- Add a working search and notifications panel
- Clean up the committed `node_modules` and `dist` folders and rely on the build step instead

## How to run the project

1. Clone the repo and run `npm install`
2. Build the Tailwind CSS output with the project's configured build script
3. Open `index.html` in your browser
