# oresearchlab.github.io

Research site of Olivier Cots, [oresearchlab.github.io](https://oresearchlab.github.io): VitePress, English by default and French under `/fr`.

Sister sites with the same navigation bar and style: [ocots.github.io](https://ocots.github.io) and [ocourses.github.io](https://ocourses.github.io).

## Develop

```bash
git clone --recurse-submodules git@github.com:oresearchlab/oresearchlab.github.io.git
npm ci
npm run dev      # http://localhost:5173
npm run build
```

- **Style**: from [design-tokens](https://github.com/ocots/design-tokens), a submodule pinned on a tag. `npm run dev` and `npm run build` first run `ocots-style build`. To update: `git -C design-tokens fetch --tags && git -C design-tokens checkout vX.Y.Z`, then commit.
- **Navigation bar**: `design-tokens/vitepress/nav.ts`, shared by the three sites.
- **Deploy**: GitHub Actions (`.github/workflows/deploy.yml`) on every push to `main`; Pages source is "GitHub Actions". Project sites of the organisation stay under `/<repository>/`.
