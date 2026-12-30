# SchoolBros Embed

Embed free browser games on your website, blog, or portal using a single responsive `<iframe>`. No installs, build step, or API key required.

- Homepage: https://schoolbros.uk
- Browse embeddable games: https://schoolbros.uk/embed-games/
- Partnerships: https://schoolbros.uk/partnerships/

## Quick start

Pick a game slug from the embed catalog and drop this snippet into your HTML:

```html
<div style="position:relative;width:100%;aspect-ratio:16/9;">
  <iframe
    src="https://schoolbros.uk/embed/?game=YOUR_GAME_SLUG"
    title="SchoolBros Browser Game"
    style="position:absolute;inset:0;width:100%;height:100%;border:0;"
    allow="autoplay; fullscreen; gamepad; accelerometer; gyroscope; clipboard-write"
    allowfullscreen
    loading="lazy">
  </iframe>
</div>
```

Replace `YOUR_GAME_SLUG` with a slug from the catalog.

### Size options

**Responsive 16:9 (recommended)** — scales to fit any container width:

```html
<div style="position:relative;width:100%;aspect-ratio:16/9;">
  <iframe
    src="https://schoolbros.uk/embed/?game=YOUR_GAME_SLUG"
    title="SchoolBros Browser Game"
    style="position:absolute;inset:0;width:100%;height:100%;border:0;"
    allowfullscreen
    loading="lazy">
  </iframe>
</div>
```

**Fixed height** — stretches full width at a set height:

```html
<iframe
  src="https://schoolbros.uk/embed/?game=YOUR_GAME_SLUG"
  title="SchoolBros Browser Game"
  width="100%"
  height="600"
  style="border:0;"
  allowfullscreen
  loading="lazy">
</iframe>
```

**Fixed size (800×600)**:

```html
<iframe
  src="https://schoolbros.uk/embed/?game=YOUR_GAME_SLUG"
  title="SchoolBros Browser Game"
  width="800"
  height="600"
  style="border:0;"
  allowfullscreen
  loading="lazy">
</iframe>
```

## Demo

This repo includes a simple `index.html` demo ready for GitHub Pages. Set `GAME_SLUG` at the top of the script inside `index.html` to any game you have permission to share and open it in a browser.

## FAQ

**Is an API key or account required?**  
No. Just copy the iframe code and paste it into your page.

**Does the player include fullscreen and reload buttons?**  
Yes. The embedded player bar includes reload and fullscreen controls.

**Does it work on mobile screens?**  
Using the `aspect-ratio: 16/9` wrapper above keeps the frame responsive across desktop, tablet, and phone widths.

**How do I report a broken game or request a feature?**  
See [CONTRIBUTING.md](CONTRIBUTING.md) or email `info@schoolbros.uk`.

**Are the games covered by this repo's license?**  
No. The MIT license in [LICENSE](LICENSE) covers only the code and docs inside this repository. Games belong to their respective creators and publishers.

## License

MIT — see [LICENSE](LICENSE) for details.
