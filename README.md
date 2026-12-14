# Bomb Defusal Manual

ECE 4760 final project website by aish, keira, and raidul.

Live site: https://aishmaries.github.io/amm3369_kc2272_ri65/

## Folder layout

```
index.html                home: clickable box, flip-to-fuse, RFID-tag navigation
introduction.html         report sections
high-level-design.html
results.html
conclusions.html
appendices.html
manual.html               page-by-page manual viewer + PDF download
timer.html                module pages
rfid.html
lcd.html
buttons.html
morse-code.html
fuse.html                 fuse mechanism + power harnessing
css/style.css             all styling
js/main.js                menu, flip, tag dragging, manual viewer, photo zoom
images/                   box photos, logo, tag, paper texture
images/modules/           one photo per module
manual/                   manual page images, thumbnails, PDF
fonts/                    Special Elite + Courier Prime (self-hosted)
vendor/katex/             math rendering (used on high-level-design and results)
```

## Editing

- Text marked `[ PLACEHOLDER ]` is in `<p class="todo">…</p>`. Replace it with a plain `<p>…</p>`.
- The header and footer are copied into every page. If you change the menu, change it in all 13 HTML files.
- Math: write `\( … \)` for inline math and `$$ … $$` for display math on pages that load KaTeX (high-level-design, results). To add math to another page, copy the three KaTeX lines from the `<head>` of `high-level-design.html`.
- Hotspot positions on the home page are percentages (`style="left:…;top:…"`) of the box photo. If you replace `images/box-front.jpg` with a different crop, those numbers need updating.
- Keep file names lowercase with no spaces. GitHub Pages is case-sensitive.
