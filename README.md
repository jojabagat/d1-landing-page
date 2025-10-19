# D1 Project

> A responsive web layout built with HTML & SCSS based on the Sketch design.

## Table of Contents

-   [Overview](#overview)
-   [Demo](#demo)
-   [Features](#features)
-   [Technologies](#technologies)
-   [Getting Started](#getting-started)
    -   [Prerequisites](#prerequisites)
    -   [Installation](#installation)

## Overview

This project replicates the design shared via Sketch — the link: https://www.sketch.com/s/b64abf59-7130-4a35-8e1f-ad421a6ee9e2  
Using HTML and SCSS, it implements key sections:

-   Full-width hero with image background and overlay text
-   Feature cards (image + heading + paragraph) laid out in a row
-   Step cards (numbered image + content)
-   Marquee section with icons and text scrolling horizontally
-   Ordered lists with image-icons as list markers

The goal is a **clean, responsive** and maintainable layout.

## Demo

Insert link to live demo or screenshots here.

## Features

-   Responsive layout with Flexbox
-   SCSS variables, nesting & mixins for reuse
-   Marquee animation without horizontal scroll
-   Accessible markup: semantic HTML, alt text, ordered lists

## Technologies

-   HTML5
-   SCSS (Sass)
-   Optional: build tool (e.g., `sass --watch`)

## Getting Started

### Prerequisites

-   Node.js & npm (if using Sass CLI)
-   A code editor (e.g. Visual Studio Code)

### Installation

```bash
# clone the repository
git clone https://github.com/jojabagat/d1-landing-page.git
cd d1-landing-page

# install Sass globally if needed
npm install -g sass

# watch SCSS
sass --watch styles/main.scss styles/main.css
```
