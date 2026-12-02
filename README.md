[README.md](https://github.com/user-attachments/files/35749136/README.md)
# off-the-shelf# OFF THE SHELF. — Issue 001

Static website; no build tools or dependencies required.

## Publish on GitHub Pages
1. Create a new public repository named `off-the-shelf`.
2. Upload `index.html`, `style.css`, `books.js`, `app.js`, and `.nojekyll` to the repository root (not inside a subfolder).
3. In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`, then Save.
4. Use the Pages URL shown by GitHub. All article URLs use hash routing, so refreshing them works on GitHub Pages.

## Finish your literature log
Open `books.js`. Each book has a stable ID. The last line maps the rows into objects and initializes `reaction` and `advisory` as empty strings. Add the following after that line, replacing the sample text with your own 3–4 sentences per section:

```js
Object.assign(BOOKS.find(b => b.id === 'neon'), {
  reaction: `Your personal reaction here.`,
  advisory: `Your teen appeal or library use here.`,
  extraLinks: [{label:'Author interview',url:'https://example.com/'}]
});
```

Repeat for all 15 IDs. Remove the example link or replace it with a verified destination. Confirm the three missing grade ranges and the exact course category labels. `Demon Slayer` lists 2016 original publication and 2018 English edition. The cover images load from Open Library and may show different editions; if unavailable, the site displays a typographic fallback. For exact cover editions, save authorized images locally and change `cover()` in `app.js` to point to them. Google Fonts are optional; fallback fonts are provided. The site was syntax-checked locally; visual rendering, external images and real-browser accessibility still need checking before submission.

## Version 2
Replace index.html, style.css, app.js and books.js and add accessibility.js. If you already added reflections to books.js, preserve your Object.assign entries when merging. Covers use object-fit: contain. The Accessibility button saves contrast, size, spacing, motion and link preferences locally. Each article has browser-based speech controls; voices and availability depend on the device. No audio starts automatically. These features do not constitute a full WCAG conformance audit.
