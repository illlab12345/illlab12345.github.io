# Haozengran Wang — Academic Website

This site uses the [PRISM academic homepage builder](https://github.com/xyjoey/PRISM) (MIT License). Its Next.js source and components are retained here; personal details live in `content/` and assets in `public/`.

GitHub Actions builds the static export and publishes it to [illlab12345.github.io](https://illlab12345.github.io/) on each push to `main`.

To edit the site locally, use Node.js 22 or later, run `npm ci`, then `npm run build`. The generated site is in `out/`.