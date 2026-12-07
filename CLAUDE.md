# aretic-systems.github.io (HAL website)

Public marketing site for HAL, by Aretic Systems (formerly Halxr). Audience: adult language learners joining the early access list. Owners: Joseph diTommaso (@jditommaso1), Patrick Myers (@pmyers16). Product code is in the private `aretic-systems/HAL` repo.

## What HAL is (the positioning the site must carry, 2026-12-07)

- HAL is a platform for **human agentic learning**. It uses control theory to optimise curriculum and content generation, for each learner and across all learners.
- It is NOT an LLM, an AI wrapper, an AI teacher, an AI tutor or a chatbot. Never use those words for HAL. No "VR classroom" and no "agentic teacher".
- Launch: language learning for adults, as an alternative to tutor marketplaces (Preply, italki, Cambly). Promise: an entire classroom for every learner. Problem: instructional mismatch.
- "Tutor" appears only in the problem paragraph, the comparison section and the first FAQ, never as a description of HAL.
- Audience: adult language learners (early access list).

## Tone and design

- Dark design (v5, 2026-12-07). Tokens in `hal/styles.css` `:root`: ground #03090B, surface #0D1315, surface-2 #121E1F, line #3E5E5D (borders only, never text), ink #E8EEEE, ink-body #D3D4D4, ink-quiet #9FB0B1, signal cyan #66C0C6 (eyebrows, icons, diagram lines, focus rings), learner orange #E0893A (the primary button ONLY; one orange element per screen).
- Section backgrounds: 1-2 ground, 3-4 surface, 5-8 ground, 9-10 surface. Adjacent sections share a background on purpose.
- Type: Newsreader (headings, weight 400) and IBM Plex Sans (body, 400/500, line height 1.7). Never Inter, Sora, Lexend, Martian Mono or any monospace/typewriter font.
- 4px radius, 1px borders, no shadows, gradients or glow. Thin outlined cyan SVG icons, no icon font. Motion: a gentle fade-in on scroll only, off under prefers-reduced-motion.
- Never: "FIG. 01 //" labels, invented numbers or statistics, fake testimonials or logos, AI-generated images of people, pricing.
- Placeholders: hero product image and the skills-view screenshot are empty boxes until real images exist. Don't add stock or AI images.
- Logo: the trident mark next to "HAL" (inline SVG `<symbol id="trident">`, also the favicon), in cyan.
- Bump the `styles.css?v=` number in hal/index.html when CSS changes (GitHub Pages caches for 10 minutes).
- Earlier designs are tagged in git: `dark-design-v1`, `light-design-v2`, `learner-field-v3`; the "HAL console" light design is the last commit on main before v5.

## Code

- Static site in `hal/`: `hal/index.html`, `hal/styles.css`, `hal/favicon.svg`, `hal/images/`. Keep asset paths relative so they resolve under `/hal/`. The root `index.html` is only a placeholder that forwards to `/hal/` until there is an Aretic Systems company page. No framework, no build step. The only JavaScript is the small inline script that sets the footer year, turns the early access form into a mailto: email (no form backend yet), and runs the fade-in; keep JS minimal.
- This repo is the org site `aretic-systems.github.io`, hosted on GitHub Pages from `main` (root) at https://areticsystems.com; HAL is at https://areticsystems.com/hal. `.nojekyll` disables Jekyll processing.
- Must work at phone width (16px side gutters, no horizontal scroll) and respect `prefers-reduced-motion`.

## Content rules

- Never publish claims we can't back up (traction numbers, partners, customer logos, results). Every research finding names its citation.
- The site says HAL improves across all learners ("It gets better with every learner"). Don't add privacy or data-deletion promises; there is no published data policy yet.
- Draft state: the `noindex` meta tag and the "Draft" top bar stay until both founders approve. Custom domain: areticsystems.com (the `CNAME` file in the repo root must stay, or the domain disconnects). areticsystems.com needs the four GitHub Pages A records at Namecheap (185.199.108-111.153) and `www` as a CNAME to aretic-systems.github.io. areticsystems.ai and halxr.com are redirected by Cloudflare (halxr.com/* goes to areticsystems.com/hal/*), not by this repo.
