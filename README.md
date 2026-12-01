# Naveed Shaikh — portfolio

Static site intended for GitHub Pages, served at `naveed.is-a.dev` (CNAME → `nonhumanperson.github.io`).

## Publish

1. Create a **public** repo named `naveed-portfolio` under `NonHumanPerson`.
2. Push these files to `main`.
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)`.
4. Wait for the first build, then add the custom domain `naveed.is-a.dev` (the `CNAME` file already does this) and tick **Enforce HTTPS**.

`CNAME` must stay in the repo root, otherwise GitHub drops the custom domain on every deploy.
