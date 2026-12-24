# Rey — Portfolio (clean draft)

A cleaner, standalone draft of Dammyy/Rey's portfolio, rebuilt from the
uploaded `index.html` and README. The original folder's `css/style.css`,
`js/data.js`, `js/main.js` and `assets/` were not uploaded, so this draft is
one `index.html` (styles and script inline) plus an `assets/nfts/` folder
holding the NFT gallery images, so keep the folder together when moving it.

Plain HTML, CSS and JavaScript. No build step, no frameworks.

## Preview

- Quickest: double-click `index.html`, or
- In VS Code: right-click `index.html` → **Open with Live Server**
  (install the Live Server extension first if needed).

## What changed in this draft

- One clean file: no missing CSS/JS references, so it loads styled everywhere.
- Calmer branding: near-black background, mint + lime accents, Syne display
  type with DM Sans body and DM Mono labels.
- Shorter nav (About, What I build, Work, Focus, Contact) instead of eight links.
- Sections kept honest: no invented stats, projects or links. KREVA,
  Rey's Inner Circle and this portfolio are the selected work shown.
- Removed the custom cursor; kept keyboard focus styles, skip link,
  mobile menu and reduced-motion support.
- Removed the placeholder canonical/OG URLs (they pointed at a Vercel domain
  while the old README deployed to Cloudflare). Add the real domain after deploy.
- NFT gallery added 2026-12-23: 41 minted pieces (40 images + 1 video)
  from Dammyy's uploads, exact duplicates removed, same character on a
  different background kept as a separate piece. Three self-created pictures
  (including Rey's cherished original X PFP) were removed from the gallery
  because they are not NFTs. Pieces are grouped with lookalikes side by side
  and labelled with random numbers between 1 and 1000. The landing page shows
  only a teaser box with a four-piece collage; clicking it opens the full
  gallery as a popup, and clicking a piece inside opens a large viewer with
  previous/next navigation and a back-to-gallery button. Holding/Sold status and
  collection names still to be supplied by Dammyy.

## Still to add (needs the full original folder or Dammyy's input)

- Real stack, experience, case studies and project cards from `js/data.js`.
- Contact links beyond Telegram and X (email, GitHub, Discord).
- A 1200×630 `og-image.png`, then `og:url`, `og:image` and `canonical` tags.
- CV PDF link in the hero, if wanted.
- Testimonials, ENS/wallet copy button, blog posts.

## Deploy (from the original README)

Cloudflare Pages: connect the GitHub repo, framework preset **None**,
no build command, output directory `/`. Every `git push` redeploys.
