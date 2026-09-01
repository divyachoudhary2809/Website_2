# Personal site

Five pages, one stylesheet, four pieces of artwork. No JavaScript, no build step, no dependencies to install. Edit the files, commit, and GitHub rebuilds the site in about a minute.

## What's in the folder

```
index.html          Home — headline, kymograph, intro, three research cards
research.html       Research — three themes, each with a figure
publications.html   Publication list
cv.html             Short CV; links to cv.pdf if you upload one
404.html            Shown if someone hits a bad URL
style.css           All the styling. Change it once, every page updates.
assets/             The four SVG figures
.nojekyll           Tells GitHub to serve the files as-is
```

## Put it online

1. On GitHub, create a **public** repo named exactly `YOUR-USERNAME.github.io`
2. **Add file → Upload files**, then drag in *everything from this folder including the `assets` folder*
3. **Settings → Pages → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, Save
4. Wait about a minute. Live at `https://YOUR-USERNAME.github.io`

Any other repo name works too — the URL becomes `https://YOUR-USERNAME.github.io/REPO-NAME/`. All links are relative, so it works either way.

To preview before uploading, just double-click `index.html`. It opens in your browser and works offline.

## Fill in before you publish

| Find | Where |
|---|---|
| `YOUR-EMAIL@example.com` | footer of all five pages |
| `YOUR-USERNAME` | GitHub link in the footer of all five pages |
| `cv.pdf` | upload it next to `index.html` and the CV button works |

**Check the dates on `cv.html`.** I filled in the years I could confirm — IIT Delhi 2016–2020 and Khorana Scholar 2018 — but the DPhil years, postdoc start, and HFSP award year are best guesses. Every one is marked with an `<!-- EDIT -->` comment. Fix them before this goes public.

**Embargo check.** The two papers marked "Manuscript under review" are described in general terms on `research.html`. Confirm with your co-authors and journals before posting if either has a press embargo.

## Making changes

Every editable block is marked:

```html
<!-- EDIT: your intro. Two or three paragraphs. -->
```

Nothing outside those comments needs touching.

**Add a publication** — in `publications.html`, copy a whole `<li> ... </li>` block, paste it at the top, change the text. No link yet? Delete the `<a href="...">` and `</a>` and keep the plain title.

**Add a CV line** — in `cv.html`, copy a `<li>` from the section you want. The pattern is `<span class="when">years</span>` then `<span class="what">`.

**Add a research theme** — in `research.html`, copy a whole `<div class="row"> ... </div>` block.

**Add a page** — copy `404.html`, rename it, replace the content between `<main>` and `</main>`. Then add a link to the `<nav>` block on all the other pages.

### Changing the look

Everything visual lives in the first 25 lines of `style.css`:

```css
--ink:#16191d;      /* body text */
--paper:#ecefea;    /* page background */
--accent:#0f6d78;   /* links */
--accent-2:#8d6f10; /* current-page underline */
```

The fonts are Newsreader and IBM Plex Mono, loaded from Google Fonts in each page's `<head>`. To swap them, change the `<link>` line and the `--serif` / `--mono` variables.

### The artwork

The four SVGs in `assets/` are static drawings generated from the science in your papers — a kymograph of lineages, a lineage tree of basal-body accumulation, a competition chamber after one lysis event, and a promoter map. They're plain files: replace any of them with a real figure of the same name and the page picks it up. Keep them roughly the same aspect ratio and they'll drop straight in.

## Custom domain

Add a file named `CNAME` containing one line, e.g. `divyachoudhary.com`, then point a CNAME DNS record at `YOUR-USERNAME.github.io`.
