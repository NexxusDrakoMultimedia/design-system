# Values and statements

These three statements are part of the brand, not extras. Please use the wording below as written. Don't soften it, cut it shorter than the short forms, or swap in generic boilerplate.

## Acknowledgement of Country

Nexxus Drako Multimedia is made in Meanjin, on Jagera (Yagara) and Turrbal land. Every acknowledgement names both peoples, says sovereignty was never ceded, and calls the land what it is: stolen.

**Long form** (website footer and About page, YouTube and Twitch About sections, book copyright pages, album liner notes, press kits):

> Nexxus Drako Multimedia is created on the stolen lands of the Jagera and Turrbal peoples, in what is now called Brisbane. Sovereignty was never ceded. This always was, and always will be, Aboriginal land. I pay my respects to Jagera and Turrbal Elders past and present, to all Aboriginal and Torres Strait Islander peoples, and to Australian South Sea Islander peoples. Colonisation didn't end; it's ongoing, and I back First Nations-led fights for land back, treaty and truth-telling.

**Short form** (email signatures, social bios, stream end cards, merch tags, video descriptions):

> Made on stolen Jagera and Turrbal land. Sovereignty never ceded. Always was, always will be Aboriginal land.

How I use it:

- Copy the long form exactly, including the line about Australian South Sea Islander peoples. A few older copies still say "was created" or leave that line out; swap them for this one whenever you spot them.
- Always name the Jagera and Turrbal peoples. "The traditional owners of the land" on its own isn't enough.
- In the long form, write "what is now called Brisbane" (or "Meanjin"), not just "Brisbane".
- Keep "stolen land" and "sovereignty never ceded". Softer lines like "the land on which we work" don't replace them.
- This is an Acknowledgement, not a Welcome to Country. Only Traditional Owners give a Welcome.
- If the work was made or recorded on other Country, name that Country instead, or as well. Healesville and the Yarra Valley are Wurundjeri Woi-wurrung land, and Albury is Wiradjuri land.
- Set it in `body` or `body-sm` on a solid ground, never over the low-poly pattern, and keep it out of the display face.
- On websites and in app footers, put the three statements side by side (stacked on small screens) under the `heading` titles "Acknowledgement of Country", "Queer by design" and "AI usage disclosure", in that order, above the footer logo and copyright line.

### The Aboriginal flag

The long form goes with the **Australian Aboriginal flag**, designed in 1971 by Harold Thomas, a Luritja man.

With the short form, the flag is optional. Add it when there's room for it to sit properly with its credit line, like a stream end card or the back of a merch tag. Leave it off where it would be cramped or can't be shown at all, like email signatures, social bios and video descriptions. The wording stays the same either way.

- Use the official artwork, not a redraw. Keep its colours, proportions and layout exactly as they are. Don't tint it maroon or gold, and don't put a logo on it.
- On the web, set it 48px high above the statement, with this credit line under it in 12px `ink-muted`:
  > Australian Aboriginal flag designed by Harold Thomas. Vector by Trisreed via Wikimedia Commons, copyrighted free use.
- Link "Harold Thomas" to the Wikipedia article about Harold Thomas, and "Wikimedia Commons" to the file page: <https://commons.wikimedia.org/wiki/File:Australian_Aboriginal_Flag.svg>.
- Alt text: "Australian Aboriginal flag".
- Give it a 1px `line` edge, drawn as an outline so the artwork keeps its size. On the web that's the `nd-flag` class in `components/bundle.css`. The black half disappears into a dark ground without it, and `line` switches with the theme, so the edge shows on black and on white.

## Queer by design

I'm an autistic sapphic furry and a plural demigirl: transfem, nonbinary and proudly queer in most directions. Nexxus Drako Multimedia is a queer creative studio, run from inside the LGBTQIA+ community.

**Statement** (website About page, Discord rules header, press kit, community guidelines):

> Nexxus Drako Multimedia is queer-run and queer-made. Trans, nonbinary, intersex, asexual, aromantic, bi, pan, lesbian, gay and every other queer voice is welcome here, and actively backed. Not tolerated, backed. Transphobia, intersexphobia, homophobia, biphobia, acephobia and any other bigotry get you removed, no warnings and no debate. Trans rights are human rights.

How I use it:

- Write the community as **LGBTQIA+**, in full. Keep the I and the A.
- Always use a person's own name and pronouns. Mine are she/her, they/them and fae/faer.
- No "both sides" content about anyone's right to exist, and no platform for people who make it.
- Moderators enforce the statement in every NDM space: Discord, Twitch chat, YouTube comments, GonkyRacing and tournament lobbies.

### The pride flag

Whenever Nexxus Drako Multimedia flies a pride flag, it's the **Intersex-Inclusive Progress Pride flag**, designed by Valentino Vecchietti in 2021. It builds on Daniel Quasar's Progress Pride flag and adds the yellow field and purple circle from the intersex flag (Morgan Carpenter, 2013).

- Use it instead of the six-stripe rainbow flag, the Progress Pride flag or any other version.
- Use the official artwork, not a redraw. Keep its colours, proportions and order exactly as they are. Don't tint it maroon or gold, crop the chevron or put a logo on it.
- Give it clear space and its own ground, the way you would a logo. It can sit next to an NDM lockup, just not inside one.
- Alt text: "Intersex-Inclusive Progress Pride flag".
- Give it the same 1px `line` edge as the Aboriginal flag (the `nd-flag` class on the web). The white stripe disappears into a light ground without it, and the black stripe into a dark one.
- On the web, set it 48px high above the statement, with this credit line under it in 12px `ink-muted`:
  > Intersex-Inclusive Progress Pride flag designed by Valentino Vecchietti. Vector by Nikki via Wikimedia Commons, CC0.
- Link "Valentino Vecchietti" to the Wikipedia article about Valentino Vecchietti, "Wikimedia Commons" to <https://commons.wikimedia.org/wiki/File:Intersex-inclusive_pride_flag.svg>, and "CC0" to the licence.
- When the flag turns up on merch, posters, album or book art, or a Pride campaign, credit Valentino Vecchietti by name.
- Check the flag's published terms before printing it on anything that's for sale.

## AI usage disclosure

Every Nexxus Drako Multimedia project says how much AI went into it, using the [0RWX](https://0rwx.com/) framework. That covers music, novels, games, apps, streams, art, code and this design system. No exceptions, and that includes projects with no AI at all.

Pick the level that's honest for that project:

| Level | Badge | 0RWX calls it | What it means |
| --- | --- | --- | --- |
| ZER0 | `AI:0` | Hand made | AI can't read or write the work. |
| READ | `AI:R` | AI inspired | AI only read it: references, ideas, feedback. |
| WRITE | `AI:W` | AI collaboration | AI read and wrote parts of it, and I can still read and fix all of it. |
| EXECUTE | `AI:X` | AI made | AI did most of the making, and my job was to curate it. |

**Long form** (README, website About page, game and app store pages, book copyright pages, album liner notes, press kits):

> This project follows the [0RWX](https://0rwx.com/) framework at level **\<LEVEL\> (AI:\<0, R, W or X\>)**, which 0RWX calls \<what 0RWX calls it\>. \<One or two sentences on what the AI did, naming the model or tool, and what I did.\>
>
> I'm not anti-AI, and I'm not pro-AI either. I'm pro choice: you get to decide what you're comfortable with, and this disclosure is here to help you do that. If generative AI really isn't your thing, that's fair, and this project probably isn't for you. And if you're bringing far-right politics along, this isn't the place for you either.

For a ZER0 project, the sentence about the AI can just be: "No AI touched this one. It's hand made, start to finish."

**Short form** (email signatures, social bios, stream end cards, merch tags, video descriptions):

> AI usage: 0RWX AI:\<0, R, W or X\> (\<what 0RWX calls it\>).

How I use it:

- Every project gets one, and its level gets decided before it goes public, not after someone asks.
- Be honest about the level. When I'm unsure between two, I pick the higher one.
- Name the tools and models that did the work (for example "Claude, by Anthropic"), and credit the people too. If a model did most of the work, the disclosure says so.
- Keep the pro user choice paragraph as written, including its last two lines. Don't sharpen it or cut it down.
- If the AI use changes, update the level everywhere the disclosure appears.
- Set it in `body` or `body-sm`, like the other two statements. In website and app footers, it's the third column, under the `heading` title "AI usage disclosure" (see the footer rule in the Acknowledgement section).

### The 0RWX badge

Each level has an official badge, made by Namtao Productions (the people behind 0RWX) and released into the public domain (CC0). They're all in the 0RWX group.

- Use the badge for the project's level next to the long form. With the short form it's optional, like the Aboriginal flag: add it when there's room, and leave it off in bios, signatures and video descriptions.
- Use the `-light` file (a black badge) on white, light or gold grounds, and the `-dark` file (a white badge) on black or maroon.
- Use the official artwork, not a redraw. Don't recolour it maroon or gold, stretch it, crop it or put a logo on it.
- On the web, set it 48px high above the statement, the same as the flags, with this credit line under it in 12px `ink-muted`:
  > 0RWX badge by Namtao Productions, CC0.
- Link "0RWX" to <https://0rwx.com/>, "Namtao Productions" to <https://www.namtao.com/>, and "CC0" to the licence.
- Wherever the badge turns up off the web, like a book copyright page, liner notes or a press kit, credit Namtao Productions by name with the same line.
- Alt text: the badge code and what 0RWX calls the level, like "0RWX AI:X, AI made".
