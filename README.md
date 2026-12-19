# UTARA Intelligence website

A responsive, dependency-free website and interactive frontend prototype for UTARA Intelligence. It can be deployed to Netlify as a static site; `netlify.toml` publishes the repository root and provides client-side route fallback.

## Run locally

From this directory, serve the files with any static web server, for example:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Deploy to Netlify

This is a static site: it has no build command, package install, environment variables, or paid service requirements.

1. Push the `main` branch to GitHub.
2. In Netlify, choose **Add new site → Import an existing project**, connect GitHub, and select `utaraintellegance/utara-intelligence-website`.
3. Use the `main` branch. Leave **Build command** empty and set **Publish directory** to `.`. `netlify.toml` already declares these settings and the SPA route fallback.
4. Choose **Deploy site**. After deployment, open the assigned `*.netlify.app` URL and check the home page, a nested route (for example `/services/website`), and a hard refresh on that route.
5. Before enabling search indexing, replace the example `utaraintelligence.com` host in `robots.txt` and `sitemap.xml` with the actual Netlify URL or confirmed custom domain.
6. To use a custom domain, add it under the Netlify site's **Domain management** settings, apply the DNS records Netlify provides at your domain registrar, and wait for Netlify HTTPS provisioning to complete.

There are no secrets or environment variables to configure. Git-connected Netlify deploys again after each push to the configured production branch.

## Included

- Home, about, services, industry solutions, concept projects, insights, FAQ, contact, legal, client portal preview, and admin preview routes.
- Responsive navigation, English/Indonesian interface copy, theme toggle, and local privacy notice.
- Browser-based solution finder, preliminary cost estimator, project brief generator, and digital readiness self-assessment.
- WhatsApp message links using UTARA's supplied number.
- Project and article search/filter controls.

## Prototype limitations

There is no backend, authentication, database, or file storage. The contact form prepares a WhatsApp message and does not submit or store it. Portal and admin pages use demonstration data; administrator pricing edits are saved only in the current browser. Estimator values are configurable samples, not official prices. Replace the sample values in `app.js` before publishing, or connect a secure backend for shared configuration. The Admin preview is not a shared configuration system.

All portfolio entries and portal/admin records are demonstrations. No business outcomes are guaranteed.
