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

- **Style**: from [ocots-style](https://github.com/ocots/ocots-style), a submodule pinned on a tag. `npm run dev` and `npm run build` first run `ocots-style build`. To update: `git -C ocots-style fetch --tags && git -C ocots-style checkout vX.Y.Z`, then commit.
- **Navigation bar**: `docs/.vitepress/nav.ts`, the same file in the three sites.
- **Deploy**: GitHub Actions (`.github/workflows/deploy.yml`) on every push to `main`; Pages source is "GitHub Actions". Project sites of the organisation stay under `/<repository>/`.
