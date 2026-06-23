# DonatiTech Landing Page

Standalone static landing page for `donatitech.org`.

## Files

- `index.html`
- `style.css`
- `script.js`

## Cloudflare Pages Deployment

1. Push this folder to a GitHub repository, or upload it directly in Cloudflare Pages.
2. In Cloudflare, go to **Workers & Pages**.
3. Select **Create application**.
4. Choose **Pages**.
5. Connect your repository.
6. Set the project root to `donatitech-landing` if this folder lives inside a larger repo.
7. Use these build settings:
   - Framework preset: `None`
   - Build command: leave blank
   - Build output directory: `/`
8. Deploy.
9. Add the custom domain `donatitech.org` in the Pages project settings.
10. Follow Cloudflare’s DNS instructions to point the domain to the Pages project.

## Custom Domain

After deploying to Cloudflare Pages, connect the custom domain:

https://donatitech.org/

The site should use the custom domain instead of the `.pages.dev` preview URL once DNS and SSL are active.

## Local Preview

```bash
python -m http.server 4190
```

Then open `http://localhost:4190`.
