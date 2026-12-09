# CUBEVERSE — The Puzzle Index

A responsive, GitHub Pages-ready speedcube and twisty-puzzle catalog with **58 initial model entries across 27 puzzle families** and 11 editorial ranking categories per family (297 boards total).

## Features

- Search cubes by name, brand, puzzle family, tags, and description.
- Separate leaderboard pages for each puzzle family.
- 11 ranking categories: Overall, Performance, Pure speed, Appearance, Recommended, Value, Beginner, Premium, Durability, Innovation, and Popularity.
- Every board supports positions #1–#1000. Use **Open slots** to display unranked positions.
- Product profiles, linked photo references where available, favorites, four-way compare, brand directory, and a local suggestion queue.
- Responsive dark UI and progressive web app service worker.

## Run locally

Open `index.html` in a browser. For PWA install/offline caching, serve it from localhost or an HTTPS host (GitHub Pages is HTTPS).

## Publish with GitHub Pages (Android-friendly)

1. Create a new repository on GitHub. A simple name is `cubeverse`.
2. Open the repository and choose **Add file → Upload files**.
3. Extract the downloaded ZIP on your device, open the extracted folder, then upload `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, and the complete `assets` folder. Keep `index.html` at the repository root; GitHub Pages looks for the entry file at the root of the publishing folder.
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Choose branch **main** and folder **/(root)**, then press **Save**.
8. After GitHub finishes publishing, the site address will appear in the Pages section, usually `https://YOUR-USERNAME.github.io/cubeverse/`.

## Editing the catalog

The product catalog is in the `products` array inside `index.html`. Each entry has an ID, model name, brand, puzzle family, original description, tags, optional product photo URL, optional source page, and optional labels such as `recommended`, `hot`, or `new`.

The puzzle-family list is in `puzzleList`. Ranking category tabs are in `rankTabs`. Initial editorial ordering is supplied in the `scores` object and the `score()` function. These are editorial placeholders, not official WCA data or lab test results.

## Accuracy and image notes

- The app intentionally labels its rankings as editorial. They are not official world rankings and should not be interpreted as measured speed results.
- Empty leaderboard positions are deliberately shown as open slots rather than invented cube models.
- Some rows use retailer product images; other rows use a generated CSS illustration until a specific product image is verified. Exact editions and specs can vary by seller and configuration.
- External photo URLs require an internet connection and may change if the original retailer moves its image. The app has a built-in visual fallback if an image stops loading.
- Favorites and suggestions are stored in browser local storage; they do not sync between devices.

## Sources used for initial model selection / reference checks

- TheCubicle, *Best Cubes of 2026*: https://www.thecubicle.com/en-asia/collections/best-cubes-of-2026-h1
- SpeedSolving, *Best Speedcubes: Community Guide*: https://www.speedsolving.com/pages/best-cubes/
- SpeedCubeShop, *Best Rubik's Cubes of 2026*: https://speedcubeshop.com/blogs/guides/best-rubiks-cubes
- Selected product photo/reference pages are linked from the relevant cube profile in the app.
