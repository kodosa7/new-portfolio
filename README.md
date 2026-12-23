# My Portfolio Website

## The brief introduction of my Front-End projects

This is the web portfolio summarizing my knowledge
with the goal of finding a job.

## Technologies used
-   ReactJS
-   SCSS

## Test locally without internet

With Node.js and the project dependencies already installed (`npm install`
requires internet the first time), run:

```sh
npm run build
npm run preview -- --host 127.0.0.1
```

Open the local URL printed in the terminal (normally http://127.0.0.1:4173).
You can disconnect Wi-Fi or Ethernet and reload; keep the local server running.
Serve the site through this URL rather than opening `dist/index.html` directly.

Check the header at desktop and mobile widths (including 320px), switch between
EN and CS, and open the menu to check the section links. The name and specialties
should stay left aligned with no portrait or empty image column.

Fonts, Normalize CSS, and Font Awesome currently load from external services.
Without internet or a browser cache, system fonts will be used and external icons
may be missing. External project links also require internet. The header layout
and local project images can still be checked offline.

![github_preview_image](https://github.com/kodosa7/new-portfolio/assets/57393100/14cc71f7-fbb0-40aa-9525-a32908d8105c)
