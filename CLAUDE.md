# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Dev server

Launch via the browser pane (`.claude/launch.json` defines two configs):

```bash
python3 -m http.server 3000
# or
npx serve . -p 3000 --no-clipboard
```

Open `http://localhost:3000` to preview with JS (GSAP, ScrollTrigger) fully active. The file:// protocol renders as a static snapshot — animations and counters won't fire.

## Architecture

Single-file static site: **`index.html`** contains all CSS, HTML, and JS inline.

**Brand tokens (`:root` in `<style>`):**
- `--bg` `#FAF8F5` — warm white (main background; charte cream `#FDEAAD` kept only as text on burgundy sections)
- `--bg-2` `#F1F1F1` — light gray (services section)
- `--bg-3` `#F2EDE4` — desaturated warm cream (process, faq)
- `--fg` `#7C0F27` — dark burgundy (primary text, headings, stats bg)
- `--accent` `#87AFE9` — blue
- `--gold` `#E64F61` — coral/pink (secondary accent, italic emphasis)
- `--border` `rgba(124,15,39,0.12)`

**Fonts:** Cormorant Garamond (headings, nav, titles) + Lora (body, labels) — both loaded from Google Fonts.

**JS (inline `<script>`):** GSAP + ScrollTrigger for scroll reveals, hero entrance, parallax glow, counter animation, gallery tilt. Reveal elements use `.js-ready .reveal` so they're visible without JS — `js-ready` class is added to `<html>` only after GSAP loads.

**Sections in order:** `#nav` → `#hero` → logo slider (clients, inside the hero block) → `#stats` → `#services` → `#gallery` → `#values` → `#process` → `#testimonials` → `#booking` → `#faq` → `footer`

There is no pricing section and no platform marquee anymore (both were removed on purpose; see git history if they ever need to come back).

## Section notes

**Pas de pastilles de titre** : le client n'aime pas les petites étiquettes arrondies (ex. « • NOS RÉALISATIONS ») au-dessus des titres ; elles ont été retirées partout (`.sec-label`, `.booking-pill`). N'en remets pas. Seules restent les pastilles utiles : nom du client sur les vidéos (`.vid-tag`) et boutons.

**`#stats`** — heading + 4 pastel tiles (`.stat-tile`), each with an icon, a counter (`.counter[data-target]`) and a unit in `<sub>`. Counters are animated by the "Stats counter" block in the GSAP `load` listener. Inspired by 21st.dev "Numbers Stats Grid".

**`#gallery`** ("Nos réalisations") — fan carousel (`.fan-layout` / `.fan-card`), a vanilla-JS port of the 21st.dev `card-fan-carousel` React component (GSAP; entry elastic animation, hover pushes neighbours aside, arrows + dots only if more than 7 cards). Without JS (`.js-ready` missing) cards fall back to a wrapped grid. Cards use the real photos in `assets/gallery/`; captions show on hover; a click opens the photo full size (`.pic-modal`, built in JS, Esc or backdrop closes). To add a project, add another `<figure class="fan-card">`.

**`#values`** — 4 cards (`.v-card`): icon + `NN` marker with 4 small bars (`.v-bars`, one `.on`, previous ones `.lit`). Counter and bars animate on scroll; hover lifts the card with the CSS `translate` property (not `transform`, which GSAP owns).

**`#process`** ("Notre méthode") — 4 steps with solid burgundy dots (`.p-num`) joined by a line (`.process-steps::before`, driven by the CSS variable `--line`). A GSAP timeline draws the line and pops each step in; `.p-step` intentionally has no `.reveal` class.

**`#booking`** ("Quelle est votre situation ?", sits before the FAQ): 3 intent cards. Clicking a card shows one of three panels below — `#panel-questionnaire`, `#panel-calendly`, `#panel-contact`. Calendly script (`assets.calendly.com/assets/external/widget.js`) is lazy-loaded only when the calendly card is selected. Calendly URL: `https://calendly.com/contact-prestacomm/30min`. Forms use `action="mailto:contact.prestacomm@gmail.com"`.

**`#faq`** (bg `--bg-3`): 5 `<details>`/`<summary>` accordion items. No JS needed — native HTML. Icon rotates 45° on `details[open]` via CSS. The "engagement de durée" answer now says contracts run over a few months chosen with the client. The "Que comprend exactement le contenu ?" answer now says that, for every client, we visit monthly for photo/video sessions (no "formule Premium" wording anymore).

## Menu du haut

Pastille flottante comme sur Agence Short : logo à gauche, **Accueil · Réalisations (→ `portfolio.html`) · Services · Nos plus (→ `nos-plus.html`) · Avis clients** centrés (écarts égaux, centrage exact via `position:absolute` sur `.nav-links`), bouton « Prendre un rendez-vous » à droite. Jusqu'à 641 px les 5 liens restent dans la pastille (bouton « Prendre RDV » dès 860 px) ; en dessous de 640 px ils passent dans un menu déroulant (bouton rond `.nav-toggle`, petit script inline avant le script GSAP) et le bouton devient « Prendre RDV ». Le lien de la page courante porte `aria-current="page"`. Même menu dans les deux pages.

## Footer and floating button

The footer is a brand-colour band (`.site-footer`: white logo via CSS filter, links, "Nous contacter" button, giant `PRESTACOMM` watermark `.sf-mark`) followed by a floating "Prendre un rendez-vous" button (`#fab`, shown after the first screen, hidden near `#booking`, `.pf-cta` and the footer). Both pages carry the same markup. The footer has no social-media icons or legal links yet: they need the real account URLs and the legal pages (mentions légales, etc.).

## Portfolio page

**`portfolio.html`** is a second static page ("Nos réalisations": hero, masonry grid of photos, lightbox, client logo slider, closing CTA). It is generated from `index.html` by copying its whole `<style>` block (so the brand tokens and shared components are identical) plus a page-specific CSS block at the end. **If you change brand tokens, the nav, the footer or the logo slider in `index.html`, apply the same change in `portfolio.html`.** Add a project by adding a `<button class="pf-item" data-title="…" data-sub="…">` with an `<img>`; add `data-video="assets/gallery/clip.mp4"` (short mp4) or `data-youtube="VIDEO_ID"` to open a video in the lightbox instead of the photo. The home page links to it from the gallery section.

## Page « Nos plus »

**`nos-plus.html`** présente ce que fait Prestacomm en plus des réseaux sociaux. *Image et vidéo* : 4 lignes « média + texte » en alternance (`.np-row`, `--flip` inverse) — drone (vidéo aérienne de l'Orée des Chênes), photo et vidéo pour événements (vidéo Tuilerie), photos de produits (2 photos), reportages (reel Dordogne) ; les `<video>` se lancent muettes en boucle quand elles sont visibles ; un clic sur une vidéo l’ouvre en plein écran avec le son (`.vid-modal`), un clic sur une photo l’affiche en grand (`.pic-modal`), Échap ou clic sur le fond ferme (scripts en bas de page). Puis deux rubriques : *Création de site internet* (4 sites réalisés, aperçus dans `assets/sites/`, liens externes : Foie Gras Quillot, Oh My Pop, Hôtel Le Dauphin, L’Épicerie du Château) et *Supports imprimés* : 4 tuiles pastel `.np-tile` avec des maquettes dessinées en CSS (`.mk-*` : affiche, flyer, cartes de visite, carte de remerciement), la couleur change au survol, rien ne bouge. Enfin une rubrique *Pour les particuliers* (texte seul : soirées et événements privés, mariages, prestation ponctuelle ; **aucune vidéo ni photo de soirée, c'est privé**, et aucun nom de personne). CTA de fin repris de `portfolio.html`. Même menu/pied de page que les autres pages (lien « Nos plus » partout) ; un bouton « Découvrir nos plus » sous les services de l'accueil y renvoie. Pas de prix ni de délais, pas de photo « drone » qui n'en soit pas une : ne rien inventer.

## Vidéos (« En vidéo »)

Bloc `.vid-block` présent sur l'accueil (sous le carrousel de `#gallery`) et sur `portfolio.html` (au-dessus de la grille), inspiré du portfolio d'Agence Short : titre centré, puis grille de cartes verticales 9:16 (`.vid-card`, 4 colonnes, 2 sur mobile) avec pastille du client en haut à gauche (`.vid-tag`), titre + durée en bas et bouton rond « lecture » (`.vid-play`). Les cartes jouent en boucle, sans le son, quand elles sont visibles à l'écran (IntersectionObserver, désactivé si `prefers-reduced-motion`). Un clic ouvre un lecteur plein écran (`.vid-modal`, créé en JS) qui joue la vidéo avec le son ; fermeture par le bouton « Fermer », la touche Échap ou un clic sur le fond. L'accueil n'en montre que 4 (les plus parlantes), la page `portfolio.html` les montre toutes. Pour en ajouter une : mettre le mp4 (720x1280, H.264, quelques Mo) et son affiche jpg dans `assets/videos/`, puis copier un `<article class="vid-card">` dans `.vid-grid`, **dans les deux pages**. Encodage utilisé : `ffmpeg -vf scale=720:1280 -c:v libx264 -crf 31 -maxrate 2200k -c:a aac -b:a 80k -movflags +faststart`.

## Key JS patterns

- **`.js-ready .reveal`** — elements start visible; GSAP hides them (`opacity:0, y:36px`) only after `js-ready` is added to `<html>`. Always test with a real server, not `file://`.
- **GSAP owns `transform`** on animated elements. For CSS hover lifts use the `translate` / `rotate` individual properties instead, or they get overridden.
- **Intent cards** is a self-invoking `(function(){…})()` block at the end of `<script>`, after the GSAP `load` listener. The fan carousel and the other scroll animations live inside the `load` listener.
- **Animations respect `prefers-reduced-motion`** (process, values, fan carousel); keep that when adding new ones.
- **Stats counter** runs on `.counter[data-target]` elements inside `#stats`.

## Working notes

- In the sandbox the GSAP CDN may be blocked; when testing animations locally, intercept `gsap.min.js` / `ScrollTrigger.min.js` with copies from npm (`gsap@3.12.5`).
- Statistics in `#stats` (20+, 4 M+ unverified; 30k+ "nouveaux abonnés cette année" = figure given by the client (NOT confirmed by Metricool, which only shows ≈ 3 200 gained since 18 Oct 2026; total followers of client accounts ≈ 48 000); 100 % clients kept; "4 M+" views is NOT supported (Metricool ≈ 830 000 Instagram views, organic + paid)) and the sample copy of the section headings are placeholders to confirm with the client.
