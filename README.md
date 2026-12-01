# designbyimpact.

Portfolio website of **Charles Rico**, a graphic designer from Tarlac, Philippines.

- **Pages:** Home, Portfolio, About, Contact. Each page has its own link: `#home`, `#portfolio`, `#about`, `#contact`.
- **Tech:** a single `index.html` with plain HTML, CSS and JavaScript. No build step. Fonts load from Google Fonts.
- **Images:** full-size works are in `img/`. Small thumbnails for the home-page showreel are in `img/t/`.

## Run locally

Open `index.html` in a browser.

## Publish with GitHub Pages

In the repo, go to **Settings → Pages**. Under **Build and deployment**, set the source to **Deploy from a branch**, then choose **`main`** and **`/ (root)`**.

## Add a new work

1. Put the image in `img/` (about 1000px on its longest side is enough).
2. Add a line to the `W` list in `index.html`:
   ```js
   ['file-name-without-jpg','Title of the work','Event flyers'],
   ```
   The category must be one of the existing ones: Event flyers, Social media, Branding, E-commerce, UI/UX or Collaterals.
3. Add the image's width ÷ height to the `AR` list, for example `'file-name':0.8`.
4. Make a 260px-tall copy in `img/t/` so the image also shows in the showreel.

The filter counts, the "works" sticker and the showreel update on their own.
