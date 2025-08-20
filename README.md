# Astral theme for Grav

Port of HTML5 UP's Astral theme for Grav.

> First of its kind on H5U! Astral features a flat, minimalistic design, a fully animated interface (with noscript fallbacks), and styling for all basic page elements (including blockquotes, tables and lists)

![Astral](screenshot.jpg)

## Getting Started

To use this theme:

1. Download the source code as zip.
2. Extract the entire folder to your Grav theme `user/themes` folder.
3. Set your `theme` to `astral` in Grav's `system.yml`.
4. Create the following structure as pages :

```
pages
│   ...
│
└───01.home
    │   profile.png
    │   default.md
    │
    │───other_tab
    │   │   page.md
    │
    │───another_tab
    │   │   page.md

```

- The home page will be filled by with the informations coming from `site.yml` (title/description) (the raw markdown content will be ignored)
- All the markdown files should contains in their header the values :
    - Title that will be used as tab name
    - Icon that should match the font icon name

```
---
title: Home
icon: home
---
```
- You can include a gallery of pictures and links if you defined a `gallery` item in the header

```
title: Projects
icon: code
gallery:
  - url: "https://github.com/parazite13/NativeMenuBar"
    image: "native-menu-bar.png"
  - url: "https://github.com/parazite13/ESSAdapterToXinput"
    image: "essadapter-to-xinput.png"
  - url: "https://github.com/parazite13/ScreenHueSync"
    image: "screen-hue-sync.png"
  - url: "https://github.com/parazite13/grav-theme-astral"
    image: "astral-grav.png"
---
```