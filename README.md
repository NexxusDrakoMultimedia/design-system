Nexxus Drako Multimedia is my creative umbrella: music, novels, games, streaming and graphic design, all made in Brisbane. It's part brand, part archive, part game studio and part creative playground, and this design system is what makes it all look like it belongs together.

The whole look comes down to a few things: two colours (maroon and gold), a modular display face, and Nexxus herself inside a gold ring.

## Voice

This is how Nexxus Drako Multimedia sounds, wherever the words end up.

- **First person, warm and direct.** I write as myself, Pyra, using "I" and "my", and talk to you as "you". I'm a plural system, so "we" is fine when it's all of us speaking. Spell out "Nexxus Drako Multimedia" the first time, then "NDM" is fine.
- **Honest about who I am.** Identity sits right up front, said plainly and proudly. No hedging, no apologising.
- **A bit playful, never try-hard.** Weird little ideas, creative chaos but with a plan, a suspicious number of projects. A wink is good; a joke on every line is too much.
- **Plain words, short sentences.** Say what the thing is and what it does. Skip marketing fluff and corporate filler.
- **Credit people.** Name collaborators, flag designers and tools, including AI. If a model did a lot of the work, I'll say so rather than take the credit.
- **Australian spelling** (colour, organise, licence). Give times in AEST.
- **No em dashes, and no `·` separators.** Use a full stop, a comma, a colon or brackets instead. For lists of short items, write them out ("music, games and art") or use real list markup. Both are deprecated, so clean them out of older copy when you're in there.

Real copy that sets the tone:

- "Autistic sapphic furry, plural demigirl, VTuber, and creative jack-of-all-trades based in Brisbane, working as a musician, worldbuilder, indie game developer, board game designer, and graphic designer."
- "She/her, they/them, fae/faer. Transfem, nonbinary, autistic, plural, and proudly queer in most directions."
- "I make things because I love making things."
- "This is where the weird little sparks become worlds, games, music, and stories."

A few more house rules:

- I'm based in Brisbane, not from there. I've lived there since 2021. I grew up in the Yarra Valley (Woori Yallock as a kid, Healesville as a teenager) and have deep ties to Albury, where I lived from 21 to 25. Write "based in Brisbane", never "from Brisbane".
- Nexxus is a dragon. If you need a cheeky word for her, she's a "cryptid", not a "gremlin".
- Display lines go in uppercase, running text in sentence case. Leave decorative emoji out of brand work.
- Anything public carries the Acknowledgement of Country, the Queer by design statement and an AI usage disclosure (0RWX), with the Australian Aboriginal flag and the Intersex-Inclusive Progress Pride flag. The Aboriginal flag is optional next to the short-form Acknowledgement. That includes the game and app sites, like kac.nexxusdrako.au, lmaster.nexxusdrako.au and lc.nexxusdrako.au. Every project, including the hand-made ones, needs that AI usage disclosure. The exact wording and how to lay it all out are in `values.md`.

## Colour

- The brand is `maroon` and `gold`. Pair them with each other, or with black and white. There's no third brand colour.
- Dark is home: a black `surface`, white `ink`, and headings in `accent` (gold).
- Use `surface-brand` (maroon) for banners, headers and hero bands. Display text on maroon goes in `on-brand` (gold), body text in white.
- On a gold fill, like a primary button or a highlight chip, text and icons go in `on-gold` (maroon).
- Gold text on white, or on the light `surface`, only reaches 1.4:1, so please don't. On light grounds, `accent` turns maroon for headings.
- The status colours are safe for colour-blind folks: `success` is blue rather than green, `warning` is orange, and `danger` is red. A status always comes with a word or an icon too, so colour never does the job alone.
- Borders and dividers use `line`. The focus ring is a solid 2px `focus` outline with a 2px offset: gold on dark and on maroon, maroon on light.

## Typography

- The display face is **HK Modular**, which I get through Canva. In Canva, use it for every `display-xl`, `display-l` and `heading` line.
- Anywhere HK Modular isn't licensed (the web, code, other tools), **Orbitron** from Google Fonts steps in. The `display` stack falls back to it by itself.
- Body text (`body`, `body-sm`, `label`) is **Exo 2**, which is on Google Fonts and in Canva. Load it together with Orbitron: `https://fonts.googleapis.com/css2?family=Exo+2:wght@400;600;700&family=Orbitron:wght@400;700&display=swap`.
- Anything monospaced (code, terminals, commands, the `code` style) is **Iosevka Term Slab**, ideally the Nerd Font build (`IosevkaTermSlab Nerd Font Mono`) so prompt and file-type glyphs render. The `mono` stack tries the Nerd Font first, then plain Iosevka Term Slab, then the system monospace. It isn't on Google Fonts, so it only shows up where it's installed locally or self-hosted.
- The display styles are uppercase with a little extra letter spacing. Keep long passages out of the display face; it's for shouting, not reading.
- nexxusdrako.au is hand-built on these tokens now, so it loads Orbitron and Exo 2 like everything else and doesn't use Play any more.
- If you're ever stuck on a site builder that can't load Orbitron or Exo 2, set headings and body text in **Play** (Google Fonts). Everything else stays the same: headings in `accent`, uppercase where the display styles are, and the same colours and contrast. Play is only for platforms that block the brand fonts.

## Spacing, radii, layout

- Spacing runs on a 4/8 rhythm: `space-2` inside controls, `space-4` for card padding, `space-6` between sections and `space-10` around logos.
- Buttons and cards get `radius-md`, tags and inputs get `radius-sm`, and anything round, like the avatar ring, gets `radius-full`.
- Keep colour flat, with no gradients or drop shadows, just like the logos (solid maroon, gold and black). The low-poly pattern is the only texture.

## Logos

There are three lockups, all built the same way: the avatar ring on the left and the name in HK Modular on the right. Each one comes in a maroon-ink and a gold-ink version, all in the Logos group.

- **Nexxus Drako Multimedia** (`ndm-*`) is the umbrella. Use it for business, publishing, music licensing and anything studio-wide.
- **Nexxus Drako Gaming** (`ndg-*`) is for streaming, Twitch, YouTube gaming and sim racing.
- **Nexxus Drako** (`nexxus-drako-*`) is the personal brand.
- Maroon-ink files go on white or light grounds; gold-ink files go on black or maroon. A maroon logo on maroon, or a gold one on white, just vanishes.
- Give a lockup `space-10` of breathing room. Don't recolour it, stretch it, retype the wordmark or crop the ring.
- The avatar ring on its own (Avatar group) is the profile picture and the favicon-sized mark.

## Imagery

- Nexxus is the main mascot, and the only one in the logos, the avatar ring and studio-wide material.
  - Most of the time, use the full-colour render inside the ring.
  - For square profile and social images where the ring would be too small, use `nexxus-render-lowpoly.png` (the full-colour render over the low-poly pattern).
  - For print, stickers and one-colour jobs, use `nexxus-mono-art.png` (the black-and-white manga version).
- There are four secondary mascots, all in the Mascots group: **Kazumi**, **Æsterath**, **Vega** and **Lilith**.
  - Lilith is the main mascot for Vyvræl Chess. The other three are supporting cast, for projects that suit them.
  - They don't replace Nexxus, and their outfit colours aren't brand colours. Don't recolour them or change their outfits.
  - Pick a ground that keeps the outline clear. The group's README lists the best ones for each mascot.
- The branded QR code (QR group) goes to https://nexxusdrako.au: maroon dots on gold, with Nexxus in a maroon circle in the middle. It's made for business cards, posters, stream end cards and merch tags. Print it at least 2cm wide, leave a gold border around it, and don't recolour, redraw or crop it. Scan every print proof with a phone before it goes off.
- The low-poly gold pattern (Pattern group) is the one background texture. Run it full-bleed behind social graphics, stream scenes and thumbnails. Text doesn't go straight onto it: drop a solid `maroon` or `gold` panel on top and set the text on that.

## Iconography

- Use the brand icon set (the Icons group, or the `Icon` component): 49 line icons on a 24px grid, with 2px round strokes and no fills.
- Draw icons in the colour of the text around them (`ink`, `accent` or a status token), at 3:1 or better against the ground. Put a word next to an icon unless it has an accessible label.
- No emoji standing in for icons. For platform links, use the platform's official mark rather than a redrawn one.

## Components

The React components live in `window.NexxusDrako`. Load React 18, then `components/bundle.css` and `components/bundle.js`. Each component has its own README saying what to pass it.

- **Actions:** `Button` (`primary` is the gold fill and shows up once per view, `secondary` is an outline, and there's `ghost`).
- **Content:** `SectionHeading`, `ProjectCard`, `Tag`.
- **Status:** `StatusBadge` and `Alert` (always an icon, a word and a colour together), and `LiveBadge` (maroon and gold, only while I'm actually live).
- **Identity:** `Avatar` (pass it the `avatar-ring.png` asset) and `Icon` (the brand icon set, drawn in `currentColor`).
- **Streaming:** `TwitchPanel` (a 320px panel for the Twitch About section), `LowerThird` (a maroon and gold overlay), `StreamScreen` (1920×1080 starting, BRB, ending and offline scenes) and `StreamAlert` (follow, sub, raid and tip pop-ups). The overlays look the same in either theme.
- Wherever the components run, load Exo 2 and Orbitron from Google Fonts with the link above.

## AI usage disclosure

This project follows the [0RWX](https://0rwx.com/) framework at level **EXECUTE (AI:X)**, which 0RWX calls AI made. Claude (by Anthropic) did most of the making here: the tokens, the components, the docs and the sync from my live sites. My job was to curate it.

I'm Pyra Drake, and this is my brand. I set the direction, chose the colours, fonts, logos and values, and decided what goes in and what gets thrown out. The heavy lifting was Claude's, though, and I'd rather say so than take the credit for it.

I'm not anti-AI, and I'm not pro-AI either. I'm pro choice: you get to decide what you're comfortable with, and this disclosure is here to help you do that. If generative AI really isn't your thing, that's fair, and this project probably isn't for you. And if you're bringing far-right politics along, this isn't the place for you either.
