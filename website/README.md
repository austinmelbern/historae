# Website

A static first edition for [historae.life](https://historae.life). It requires no JavaScript, dependencies, compilation, tracking or external assets.

## Local preview

From the repository root, run:

```sh
python3 -m http.server 8000 --directory website
```

Open http://localhost:8000/.

## Initial deployment

Use a Cloudflare Pages Direct Upload project. Upload the contents of this directory (not the full repository); `index.html` must be at the root of the deployed assets. The project name is suggested as `historae` if available.

Confirm the assigned pages.dev address works before adding historae.life in the Pages project's Custom domains section. Inspect existing DNS records for conflicting parking or origin entries; do not remove unrelated records. Leave secure TLS enabled. Cloudflare should provision the custom domain certificate.

Git integration for the SHA-256 repository may require separate tooling. Future CI/CD can deploy to this Direct Upload project using Wrangler, with Cloudflare credentials held only in secrets. Direct Upload projects cannot later be converted to native Git integration in place; a migration to a new project may be required.

## Verification after deployment

- Homepage, /a-beginning.txt, /llms.txt and /robots.txt return HTTPS 200.
- The invitation matches the original A-BEGINNING.md; attribution remains intact.
- The site is usable at narrow widths, with keyboard navigation, zoom, and dark mode.
- Public crawler access is not unintentionally blocked by Cloudflare settings. Read access does not grant training or redistribution rights.
- The corpus remains empty and submission services remain closed.

This change does not configure DNS, create the Cloudflare project, or deploy the site.
