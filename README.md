# North Texas Barndominiums Website

Four pages sharing one stylesheet and one script, built from the same system as the Simpson & Gardner site (buildnorthtexas.com). Final home: **ntxbarndos.com**. Until launch it runs as a preview on GitHub Pages.

| File | Page |
|------|------|
| `index.html` | Home |
| `about.html` | About, four-step process and FAQ |
| `portfolio.html` | Photos grouped as Exteriors, Kitchens & Living, Baths |
| `contact.html` | Contact (Web3Forms) |
| `assets/site.css` | All styling. Brand colors are at the top (`:root`) |
| `assets/site.js` | Photo viewer, contact form, mobile menu |
| `assets/img/` | Logo, favicon and photos. Gallery photos live in `assets/img/gallery/` |
| `llms.txt` | Plain summary of the business, pages and FAQ for AI assistants |

## Business details used

11970 FM 730 N, Azle, TX 76020 | 940-627-7051 | northtexasbarndominiums@gmail.com | Mon to Fri, 8am to 5pm | within about an hour of Decatur across Denton, Jack, Montague, Parker, Tarrant and Wise counties.

## Photos

The gallery photos came from past builds posted on the Titan Metal Buildings Facebook page (Dec 2026). Confirm with the client that each one is their work, and swap in named projects as photos and names come in.

## AI-Enhanced Content & Visibility

- About page has a visible FAQ with matching `FAQPage` structured data. **If you edit an FAQ answer, edit it in three places: the visible text, the JSON-LD block in the page head, and `llms.txt`.**
- Home and Contact carry `GeneralContractor` structured data. Keep name, address and phone identical to the Google Business Profile.

## Before launch

- Remove the "PREVIEW FOR REVIEW" bar from each page and the `noindex` meta tag.
- Create a Web3Forms access key and put it in `data-access-key` on the form in `contact.html`. Until then the form asks people to call.
- Replace `robots.txt` with the launch version: `Allow: /` for everyone, the AI crawler rules used on buildnorthtexas.com, and `Sitemap: https://ntxbarndos.com/sitemap.xml`.
- Switch the `og:url`, `og:image` and `twitter:image` tags on every page from the GitHub Pages preview address to `https://ntxbarndos.com/` (the share image is `assets/img/share.jpg`).
- In GitHub, set Settings, Pages, Custom domain to `ntxbarndos.com`, then point the domain's DNS at GitHub Pages and unpublish the GoDaddy Airo page.

## Cache busting

`assets/site.css` is linked with `?v=12` and `assets/site.js` with `?v=4`. Bump the number on all pages whenever either file changes.

---

Design Kings, LLC | Denton, TX
