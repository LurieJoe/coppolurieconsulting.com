# coppolurieconsulting.com

Marketing site for Coppo Lurie Consulting, a DBA of Lurie Labs, LLC.

Plain HTML, no build step. Served by GitHub Pages from `main` at the repo root,
with `coppolurieconsulting.com` as the custom domain (set in `CNAME`).

## Editing

Everything lives in `index.html` — markup, styles, and copy in one file.

## Publishing

    git add -A
    git commit -m "Describe the change"
    git push

GitHub Pages redeploys automatically within a minute or so. There is no separate
preview environment: a push to `main` is immediately public.

## Images

| Path                | Used for                         | Notes                          |
| ------------------- | -------------------------------- | ------------------------------ |
| `img/mark.png`      | CL monogram in the header        | from the logo lockup           |
| `img/logo.png`      | Full lockup in the footer        | includes the tagline           |
| `img/joe.png`       | Headshot, About section          | 94 px circle, `object-fit`     |
| `img/evelyn.png`    | Headshot, About section          | 94 px circle, `object-fit`     |
| `img/hero.jpg`      | Hero background (boardroom)      | 1600×977, under a navy gradient |
| `img/approach.jpg`  | **PLACEHOLDER** Approach section | replace, ~1200×900, landscape  |
| `favicon.ico`       | Browser tab icon                 | generated from the monogram    |

`img/approach.jpg` is still a generated navy graphic, not a photograph.
Overwrite it at the same path and the layout picks it up with no markup changes.
The hero sits under a dark navy gradient, so a photo with a calm, uncluttered
area behind the headline works best.

## Still to do

- Replace `img/approach.jpg` with real photography
- Point IONOS DNS at GitHub Pages, and enable Pages on `main` / root
- Review the drafted services and approach copy
