# geh-corporate-website
Official corporate website for GEH Consulting International Limited, a Nigerian-based consulting company connecting businesses with opportunities through strategic consulting, business development, digital solutions, research, partnerships and capacity building.

## Technology

- Astro
- Tailwind CSS
- TypeScript
- Netlify Forms

## Node.js requirement

This project requires Node.js `22.23.4` or newer. The `.nvmrc` file and `netlify.toml` pin Netlify builds to Node.js `22.23.4`.

## Local development

Use Node.js `22.23.4` or newer, then:

```bash
npm install
npm run dev
```

Open the local URL shown by Astro.

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Deploy through GitHub and Netlify

1. Push this repository to GitHub.
2. In Netlify, select **Add new project**, then **Import an existing project**.
3. Choose the GitHub repository.
4. Confirm the build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Deploy the site.
6. After the first deployment, submit a test enquiry while connected to the live Netlify URL.

The `netlify.toml` file contains the build settings.

## Custom domain

After confirming the official domain, set the Netlify environment variable:

```text
PUBLIC_SITE_URL=https://confirmed-domain.example
```

Replace the example only with the official confirmed domain. Configure the domain under **Domain management** in Netlify and follow Netlify's DNS instructions. DNS records should not be inferred or added until the domain owner confirms the domain and records.

Do not enable a sitemap or canonical URL with an unconfirmed domain.

The `@astrojs/sitemap` integration generates `sitemap-index.xml` and the page sitemap from the six routes after `PUBLIC_SITE_URL` is configured.

## Netlify form notifications

The enquiry form is named `geh-enquiry` and uses Netlify Forms, a required `form-name` hidden field and a honeypot field.

Netlify form notifications are **not active by default**. To enable them:

1. Deploy the site to Netlify.
2. Open **Forms** in the Netlify project dashboard.
3. Confirm the `geh-enquiry` form appears after a test submission.
4. Open the form settings and add an email notification.
5. Set the recipient to `contact@gehconsultingintl.com.ng`.
6. Send and verify a test submission.
7. Confirm the sender/domain settings required for reliable email delivery.

Email notifications must not be considered active until this configuration is complete and verified. Never place credentials or API keys in source files.

## Updating team profiles

Edit `src/data/team.ts` to update names, titles, biographies and image paths.

Actual executive photographs should be placed in `public/images/team/` using these names:

- `ceo.jpg`
- `executive-director.jpg`
- `operations-director.jpg`
- `business-development-director.jpg`
- `research-director.jpg`
- `partnerships-director.jpg`
- `marketing-director.jpg`

Set the corresponding `image` value in `src/data/team.ts`. The current temporary profiles contain no invented names or biographies. No logo is currently included; the header and footer use a text-based temporary brand treatment until an official image is supplied.
