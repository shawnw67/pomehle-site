# PomeHLE site

Astro static site. Compatibility reports are maintained in `src/data/compatibility.json`; preserve source links and mark missing versions or platforms as unknown. The logo is from the [PomeHLE repository](https://github.com/shawnw67/PomeHLE/tree/trunk/PomeHLE_Adaptive_Icons_Smaller). No gameplay screenshot has been included because permission to reuse one was not established.

## Local preview

Requires Node.js 22.23.4 or newer (Node 24 recommended). Run:

```sh
npm ci
npm run build
npm run preview
```

Open `http://localhost:4321/pomehle-site/` (English: `/pomehle-site/en/`). If the environment blocks Astro's telemetry configuration directory, prefix commands with `ASTRO_TELEMETRY_DISABLED=1`.

## GitHub Pages

1. Create a separate repository named `pomehle-site` and put the contents of this directory at its root. No emulator repository changes are needed.
2. In repository Settings → Pages, select **GitHub Actions** as the build source.
3. Push the site to the `main` branch when ready to publish, or run the workflow manually. `.github/workflows/deploy.yml` builds and deploys the static `dist` directory. 
4. The default URL is `https://<owner>.github.io/pomehle-site/`. For a differently named repository, update `BASE_PATH` in the workflow to `/<repository-name>/`.
5. For a custom domain, configure it in GitHub Pages and DNS, set `SITE_URL` to the domain origin and `BASE_PATH` to `/` in the workflow, then rebuild. If needed for the chosen Pages configuration, add a `public/CNAME` containing the domain. Do not set a CNAME until the domain is known.

The values may also be overridden locally with `SITE_URL` and `BASE_PATH`. Keep the base path wrapped in slashes.

## Verification

Production build and local browser preview tested on 2026-12-11: Chinese and English pages, download target, search and status filtering, icon loading under the project base path, and 390px mobile viewport (no horizontal overflow). The sole source-backed report is intentionally limited to the main menu; game version and test platform were not specified by its source.
