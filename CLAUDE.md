# LuvNote — project memory for Claude Code

> Brought over from the owner's Claude (phone) memory in Nov 2026. Claude Code reads this file automatically.
> **Always talk to the owner in Thai.** The owner usually calls Claude "ไบรท์".

## Owner & how to work with them
- Used to work from a phone only and isn't comfortable with HTML or code. Wants Claude to do everything end to end: build, test, commit, push and deploy, without the owner pressing anything on GitHub.
- Show a preview (screenshot or short video) before anything goes live. Only put a template on the site when the owner explicitly approves it.
- Keep the homepage copy matching what the site actually offers.
- Contact channels: TikTok **@luvnote143**, LINE ID **yingchonstom39**. Payments go through LINE transfer slips.

## What LuvNote is
- A digital love-card site: **https://luvnote.fun** (repo `cmyanything/luvnote`, GitHub Pages, domain DNS on Cloudflare).
- Model: ready-made themes. The customer picks one, fills it in, previews it free, gets a share link, and pays via LINE for paid cards. The owner unlocks paid cards on the private `/admin` page.
- Card links expire after 15 days. Music is a YouTube link that autoplays.
- Catalog categories: วันเกิด / ปริญญา / ครบรอบ / ความรัก / เทศกาล / คืนดี.
- Plans: TikTok ads using phone-mockup videos of cards playing.

## Brand & design rules
- Quiet luxury + kawaii. Mostly white with wine red/burgundy `#800020` and a little cream `#FDF7E7`. Premium, tidy, animated throughout.
- Thai fonts are brand-only: **Mali** (headings), **Mitr**, **Athiti**. English and numbers use **Fredoka** on the site; cards can use other English fonts.
- Every card scene must be balanced and centered on screen.
- Thai text must never break mid-word (letters and bubbles).
- Keep on-card instruction text minimal. Too many hints look cluttered.
- Aim for wow, mobile-first interactions, not scroll-and-read pages.
- Homepage intro: the header logo (LuvNote + bow + heart + "DIGITAL LOVE CARDS") types in on a red background. It is skipped once per session (`sessionStorage.ln_intro`) and when the URL has `?card=`.

## Tech stack
- **Frontend:** React 19 + TypeScript + Vite.
  - Customer editors: `src/Editor.tsx` and `src/components/*`.
  - Theme settings, prices and prefixes: `src/themes.ts`. Types: `src/types.ts` (`ThemeId` is `string`).
- **Card runtimes:** plain HTML in `themes/<id>/card.html`. Boot modes:
  - `#preview`: postMessage `luvnote-card` / `luvnote-ready`
  - `#xxxxxxx`: fetch `https://api.luvnote.fun/v2/cards/<id>`
  - `#demo` / `#demo-free`: autoplay loop
  - no hash: demo data
- **vite.config.ts:**
  - Derives card pages from `src/themes.ts`.
  - Copies theme assets (webp/png/jpg/svg/mp3/json).
  - Generates a missing `themes/<id>/index.html` from the themes.ts entry (`editorFonts` adds fonts).
  - `anniversary-journey` is a React viewer and is excluded.
- **Backend:** Cloudflare Worker + D1 + R2 (`worker/index.js`, `worker/media-v3.js`, Turnstile).
  - Accepts any kebab-case theme id.
  - `cleanV2` keeps `faces` and `wantPremium` and strips `premium`.
  - Admin: `POST /v3/admin/premium` with header `X-Admin-Key` sets or removes premium. Owner edits keep premium.
- **CI/CD:**
  - `.github/workflows/frontend.yml` builds and tests in the Playwright container and deploys Pages in about 4 min.
  - `deploy-api.yml` auto-deploys the Worker on push to `main` when `worker/**` changes.
- **Tests:**
  - `tests/editors.spec.ts`, `tests/r2-acceptance.spec.ts` (Playwright)
  - `tests/*.test.mjs` (`npm run test:api`)

## Adding a new template (3 places)
1. `themes/<id>/card.html` (+ assets in the same folder)
2. An entry in `src/themes.ts` (prefix letter, price, version, occasion, fields, `editorFonts`)
3. The `index.html` catalog: a `CARDS` entry, an `art()` case, and the router line `/^<prefix>[a-z0-9]{7}$/` → `themes/<id>/card.html?v=N#…`

When you change a card, bump `version`/`ver` (the `?v=` cache-buster) in themes.ts and the catalog.

## Live templates (prefix → id)
- p `pink-coquette`: Pink Coquette, birthday, the first template
- d `coquette-dream`: Coquette Dream, birthday
- m `little-memories`: Our Little Memories, birthday (polaroid album / digital camera)
- c `birthday-chat`: Birthday Chat, birthday
- v `velvet-gift`: Velvet, birthday (white-and-red gift box)
- k `sweet-cake`: Sweet Cake, birthday, **69฿**
- a `anniversary-journey`: Our Story, anniversary (React viewer, needs `startDate`)
- r `villa-amore`: Villa Amore, anniversary (Tuscan garden; uses `startDate`)
- x `vintage-christmas`: Vintage Christmas Letter, festival
- l `loy-together`: Loy Together, festival, **free + premium 49฿** (details below)
- s `sorry-meow`: Sorry Meow, คืนดี (kitten with heart beret)
- u `puppy-please`: Puppy Please, คืนดี (yellow-brown puppy)

### Loy Together details
- Scenes: intro → invite with a dodging "ไม่ไป" button → hold-to-wish → two krathongs, each with a round face photo floating above it, offset left → memory lanterns (premium only) → sky-lantern finale where 40 lanterns form a heart, with no text.
- Free: song YouTube `95s3Y8nVMV4`. 4 s after the heart, a full LuvNote promo page appears with no close button.
- Premium: up to 3 memory photos, own YouTube song, no promo, a replay button.
  - `PREMIUM = CARD.premium===true || (PREVIEW && CARD.wantPremium)`.
  - `REAL_BASE` stops real cards from inheriting demo `premium:true`.
- Catalog ids are `loy` (free, demo `demo-free`) and `loyp` (premium, 49฿). Currently `ver:4`.
- Open issue: the owner once reported that the promo didn't appear on the live site. It may be the phone's cache or a card flagged premium. Not confirmed yet.

## Handy links
- Premium editor (customer tries first, pays if they like it): `https://luvnote.fun/themes/loy-together/?plan=premium`
- Catalog deep link that opens a card's detail sheet: `https://luvnote.fun/?card=<catalog id>` (e.g. `?card=loyp`, `?card=loy`)
- Admin: `https://luvnote.fun/admin/`
- Template Lab (12 prototypes): `https://luvnote.fun/mylab/`

## Preview-only designs (NOT in this repo)
These were built in earlier chat sessions' workspaces and never pushed. If the owner wants one, it has to be rebuilt or the files re-supplied.
- **Christmas:**
  - Sticker Christmas v3
  - Christmas Crush v1
  - Snow Globe Delivery v1 (drag-to-sprinkle-snow; no shake interaction)
  - Frosted Noël v1 (white + sky blue)
  - LuvNote site-wide "Magical Christmas Experience" theme (must be switchable on and off)
- **New Year:**
  - AMOUR Editorial v1
  - Pencil Pop
  - Midnight Wish v4 (blend of 5 references)
  - Starburst v2
  - Golden Fireworks: navy v4 and Rouge v3, both using Mitr light
  - Velvet Wish v3
  - Golden Wishes v2 (uses elements cut out of the owner's golden collage image)
- **คืนดี:**
  - Golden Mend v3
  - Pixel Forgive Me v4
  - Sorry Journal v1 (Paper-app journal style)
- **Birthday:**
  - Birthday Scrapbook v3 (book theme; calendar page without Thai, small arrow for next, blow-candle button outside the page, chubby red heart after "the end")
  - Old Money (unused)
- **Anniversary:** Sketch of Us (unused)

## Skill
- The owner has a "LuvNote Creative Studio v2" skill meant to live at `.claude/skills/luvnote-creative-studio/`. It is the standard for creative direction, interactive storytelling, effects, UX and animation. It isn't in the repo yet; ask the owner for it.
