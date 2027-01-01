# catadoption.in

The website of **catadoption_pune** — a volunteer-run, Instagram-first adoption network
for indie cats in Pune and PCMC. Not an NGO, not a shelter. Adoption is free — a cat is not a
commodity.

Live at **https://catadoption.in**. Static: no build step, no dependencies, no framework —
these files *are* the site. GitHub Pages serves them; a push to `main` deploys.

## Rules baked into this site — don't undo them by accident

- **A comment is public, in a page, the stylesheet, the script or a drawing.** Anyone can read it in the page source or in this repo. Keep
  each one short and about the code beside it: a label on a drawing, or a line that stops a
  well-meaning edit. A page's history, the reasons behind it and the owner's own words are kept
  privately, outside this repo. Commit messages are public too: say what changed and why, without
  quoting her.
- **The emergency page (`resources.html`) lists only numbers each NGO publishes itself,** checked against
  their own websites, and no one's personal number, even when their own organisation publishes it: a personal
  number on a public page gets swamped, and the cases that were screened stop getting through. Re-check a number
  before adding or changing it. The line about a hurt cat says honestly that help is thin and many numbers may not
  ring; keep it honest when editing, and don't turn it into a promise that someone will come.
- **Fonts come from this site, not from Google** (`assets/fonts/`, the `@font-face` block at the top of
  `assets/style.css`, licence in `assets/fonts/OFL.txt`). Every page preloads Hind 400 and Martel 700. `resources.html`
  also preloads Hind 600, the weight of its jump links in the top, so its first card doesn't jump when that font arrives. Don't
  add a `fonts.googleapis.com` link back: it slowed every page and sent each visitor's address to Google.
  A new weight means downloading its files the same way, not linking Google for it.
- **The stylesheet link carries a version tag**, `assets/style.css?v=<first 8 of its sha256>`, so a returning visitor
  gets a changed stylesheet instead of the cached one. Any change to `assets/style.css` means a new tag on every
  page, the board included.
- **A taped photo (`.snap`) sits only on pages that can be a little informal**: About. Our own cats,
  indoors, a square crop. Not on Adopt, where people decide, and nothing that shows the view from a window.
- **Every photo carries its real `width` and `height`**, so the page keeps the space while the photo loads
  and the text doesn't jump. A photo on the first phone screen loads straight away (no `loading="lazy"`);
  photos further down wait for the scroll. The home page's kitten photo also carries `fetchpriority="high"`, and so does
  a guide's top photo when the guide opens with one.
- **A photo in a guide, on Cat care or in the shop has small WebP copies** (`assets/webp/`, 2026-12-25), named in the tag's
  `srcset`, so a phone downloads a picture its own size. The JPEG stays as `src` for old browsers. A script kept outside this
  repo makes the copies and writes the tags; run it after adding or replacing a photo, or the old copy keeps showing.
- **The path at the top of a page ("Home › Cat care › Litter") is repeated for Google as `BreadcrumbList` markup** in the
  page's head (2026-12-25). Change the two together. The home page and the board don't carry it.
- **`404.html` has `<base href="/">`** because GitHub shows it at whatever address was missing, `/a/b/c` included.
- **No page promises how long an adoption takes.** It can be a week, a month, or no calls at all, so the pages say
  there's no telling, and that kittens of 1½ to 3 months have the best chance. Don't add "about a month" back to be
  helpful: a rescuer plans around a number. The warning stays: someone who needs the cat gone by a date is told this
  is not the route. (`send-a-cat.html` panel 06 and its card, `resources.html`, the `learn.html` card; 2026-09-27.)
- **The settling timeline on `learn.html` disagrees with the internet on purpose.** The page says
  most indies settle in days rather than weeks, and names the **3-3-3 rule** (three days, three
  weeks, three months) as a foreign baseline that does not transfer. It does not transfer because
  the population is different: indies here are mostly placed as kittens, an adult indie that lets
  itself be caught is self-selected for tolerating people, and an abandoned cat was socialised
  already — while 3-3-3 describes shelter cats abroad, mostly surrendered or trapped. The owner's
  calibration, 2026-09-16. **A session that checks this against the literature will find the
  literature disagrees and will be wrong to "fix" it.** The day-one article carries the same range
  in her own voice — *"Some come out in an hour. Some take two days."* — and the two must keep
  agreeing.
- **`learn.html` carries no affiliate links, ever.** Care education is the trust layer and
  it stays clean. Since 2026-09-08 it is also the one care hub: the basics, then the article
  cards. `blog.html` is a redirect to it, kept so old links work; a new article gets its card
  on `learn.html`, newest first within its topic group (the groups stay, the owner's 2026-09-28 ruling), and a tile
  in its "Jump to a question" grid if it answers a new question. Each basics row and card has an address
  (`learn.html#vet`, `#doodh-roti`; a row opens on arrival), a Send link (the share sheet through `assets/share.js`, else
  WhatsApp) and, where her Short is posted, a ▶ Watch link to it (2026-11-16).
- **A page's top stays light, so its first screen shows what the page is for** (2026-10-27): the cats on the board,
  the items on the shop, the answer on a guide. Readers scroll happily once they can see they are in the right place;
  what loses them is a top that delays the proof. So what sits above the first card, item or paragraph is what a
  reader needs before it (a heading, a short line, a disclosure the page must carry), and anything else (a long
  lead paragraph, a big picture, a row of filters) goes below the first items or shrinks to a line. Light means fewer
  words, not fewer design elements: the pieces that make a top look finished and easy to skim, such as the board's
  white pill, its bold labels and the green bar, stay, with their text cut (2026-10-27, the board's first trim took them
  out and the page lost its look). The check: on a
  phone, most visitors, the first screen is about 390 × 660 px once the browser's bars are counted, and the top of the
  first card, item or paragraph should be on it; measure it in headless Chrome with `getBoundingClientRect().top`
  rather than by eye. The home page is the one exception, because its hero is the story the page tells.
- **The hero photo is a transparent cutout on flat sage, and that is load-bearing.**
  `assets/hero-kittens-tree.webp` (and `-800` for phones) is the owner's own kittens cut out **with the
  cat-tree bowl they sit in**, the bowl bleeding off the bottom edge. The 09-15 cut-out without the
  bowl made them float, so keep the bowl in any recut. The field
  behind them is `.pin--hero`'s own `--sage`. That is what makes the three jobs below succeed at
  once: the zoom scales the kittens against flat colour, the band rises over colour rather than
  clutter, and the copy is **ink with no scrim**, because nothing unpredictable sits behind the
  type. Dropping a rectangular photograph back into this slot re-breaks all three silently.
  WebP for the alpha channel: 69 KB for phones, 127 KB for desktop. The source photo is kept privately
  with the owner's originals, not in this repo. **On a phone the hero doesn't pin** and the band
  follows it rather than sliding over it (2026-09-26): the phone band is taller than the space
  above the kittens, so it always came to rest over their faces. Desktop keeps the slide. **On a phone the
  hero is a column, the copy and then the kittens under it** (2026-10-02): the photo takes the height the copy
  leaves, so a longer headline or sub-line can never run across their ears, and the scroll zoom grows from the
  photo's top edge for the same reason. Don't tie the photo's height back to the screen's.
- **The top of the home page has four looks, one a day in turn** (2026-12-24): the kittens alone (`photo`), with five small cat faces
  (`faces`), three photos (`three`), a notice board (`board`). The small script in the head picks the day's look and stores nothing, so the
  privacy page stays true. It is a test of which one leads more people to the cats; the words are the same in all four. `?look=board` shows one.
  Keep the order of the list in that script: the score is kept by it.
  In a window under 590px high (a phone held sideways) no look pins or fades; the top takes the height it needs. The number is in `style.css` and
  in `fadeHero` in `index.html`; change both. After adding a line to the top, look at 851 × 393 and 1366 × 600: the copy grows upward, into the logo.
- **The cats between the `home-cats` comments in `index.html`, and `assets/home/`, are written by the board's build** from the cats on the
  board that day, with the count and date line under the button. Don't edit them by hand; the next build writes over them, and that is how an adopted cat leaves the home page.
- **On the home page, every pinned scene fills the whole screen on a phone** (`.pin`, `100lvh`). At 72% the page's white showed
  below the photo while the spacers scrolled past, which were the "white strips" several sessions chased.
- **Below the hero the home page has no pinned scene since 2026-10-27**: the drawn steps on paper, then `.living` on the
  flat yellow, then the closing ask on purple. The yellow scene that sat here (one whole cat on flat yellow, a panel
  crossing it) came out because the long scroll to it delayed every reader on the way down. If a scene comes back, two
  things were tried and taken out, so don't bring them back: a cut-out blown up past its own pixels with a straight cut
  where the photo ended, and a photograph faded into a colour field. A cat cut out from above with nothing under it
  reads as falling. The closing section is colour and words, then three tiles: Instagram and two videos, each a still
  kept on this site with a link out, never an embed.
- **`.living` is the guides-and-videos half of the work** (2026-10-23; moved above the closing ask 2026-10-27): still
  tiles (full videos, or a guide until its full video is up) and links to the care hub and the shop. Its tiles carry no
  affiliate link and no disclosure; the disclosure stays on the pages that carry the links. **The one line on how the
  site is paid for (`.paid`) sits below the closing ask**, so a purchase never reads as part of getting a cat. Under the
  tiles, the cats' house doorway (`.house-door`, 2026-11-07) links to `cats-house.html`, never to Amazon, and its words
  say nothing about buying, for the same reason. **One picture leads each section** (owner's yes, 2026-11-07): the house
  doorway leads `.living`, and the guide and video tiles under it are a quiet list (`.seen--list`, a small thumbnail
  beside its caption). The closing ask keeps its three full-size tiles: as a list its videos read too small on a laptop
  (owner, 2026-11-07).
- **The `index.html` hero is a scroll sequence, not a picture** (this bullet is the desktop and its history; on a phone
  the hero neither pins nor puts the copy over the photo since 2026-09-26 and 10-02, the hero-photo bullet above). Scene 1 pins the photo and
  slides the periwinkle band up over it, so a hero photo has three jobs at once and one that does
  only the first looks shabby the moment the page moves: a subject high enough in the frame to
  survive the 16% scroll zoom; a **calm, low-detail field for the headline to sit on** — on phone
  the copy sits *over* the photo (`style.css`, the ≤768px block), so the photo itself is the
  scrim and a `text-shadow` is not a substitute; and something that still reads as *cat* in the
  thin strip left showing under the band. The flat wall in the old Unsplash hero was doing all
  three silently — which is why replacing it with a busy phone snapshot broke the page on
  2026-09-14 without a single line of CSS changing. Judge a candidate by scrolling it, not by
  looking at it. (Measured 2026-09-15: four candidates stepped through the same scroll positions
  at 390px, the phone check's width then; since 2026-12-14 it is 360 and 393, the commonest widths.)

- **The footer's `<p class="trust">` line is GENERATED — do not hand-edit it.** The three
  figures in it (Google rating and reviews, Instagram followers, cats rehomed) are written into
  every page that carries it and into the board generator from one source outside this repo, and a hand edit is
  silently overwritten on the next run. It exists because the line was hand-typed nineteen times,
  aged without anyone noticing, and had already drifted into two different wordings. If a number
  looks wrong, say so in the commit message rather than correcting it here.
- **How the site is paid for is said in one place, `about.html#paid-for`**, which the footer links
  to. The one exception is the shop's banner, which carries the owner's own fuller note (2026-11-16: that rescuers and
  adopters are never charged, the domain and AI the owner pays for, a volunteer on weekend hours) after Amazon's sentence. No page asks
  readers to buy through a link to support the site (2026-12-26): Amazon India's rules don't allow it. Neither note goes on the board or the emergency page: next to a cat, it could read as paying
  for the cat, and adoption here is free.
- **`shop.html` is Amazon only, and every card carries the free or cheaper version.** One card per product the
  guides already link, in the owner's words from that guide, with the free version's label on butter (the sketchbook layer's
  colour for it), one tagged Amazon link (`aff/shop/<merchant-item>`), and a link back to the guide; a version that costs money is labelled
  "Cheaper instead", never "Free instead" (the owner's 2026-10-23 fix to one card; two more corrected 2026-11-13; the
  labels said "… version" until 2026-11-16, when a reader with weak English took "Free version" for "this is free"); each guide's
  "Also on this site" box links to the shop. The Cuelinks links stay on their articles. A card with no guide yet
  is allowed for the bigger buys, until their guide exists; the scratcher pack's card links to the day-one guide,
  which names a cardboard scratcher without linking one (owner's call, 2026-09-28). The nav carries "Shop" on every page
  except `resources.html` (owner's call, 2026-09-26; the emergency page keeps nothing about money, as with
  the footer's paid-for link), placed after Emergency so Shop is the item a phone's one-row menu cuts off. On a phone the gap between links
  shrinks with the screen, so from about 340 px up Emergency shows whole and the start of the next link peeks out,
  which is what says the row scrolls (2026-12-14; before that Emergency was clipped, accepted 2026-11-16). A video's end card will say `catadoption.in/shop`,
  so the path stays once that video is up. **The goods come first on the screen** (owner, 2026-10-23: *"Too much
  text. Rarely see it like this on any website"*): the disclosure is one small paragraph in the banner (her fuller words since
  2026-11-16, with the banner tightened on phones to make room), still above the
  first link; each shelf opens with a round photo, one sentence and its guide link; a card's reason folds under "Why
  this one" while its free or cheaper version stays visible; two cards a row on a phone. Don't bring back the boxed
  disclosure or a long shelf intro. **A card's photo is the owner's own**, never the merchant's: a card with none
  of hers has no photo. A shelf's round photo is hers too, except where a licensed photo shows the thing better: kitten
  food, and Safety's knotted net (owner, 2026-10-23: her own balcony is closed in with windows and mosquito screens, which
  would confuse). Its alt text says what it shows. The round photo is a small copy in `assets/shelf/` (WebP, short side
  160 px, 2026-11-13), never the article's full photo: at 64 px they look the same, and the full ones came to 2.5 MB. Where hers is no longer sold, the card says the link
  is a similar one. **Shelves, in order (2026-11-16):** Day one · Safety · Litter boxes · Litter · Scratchers (the cats'
  house doorway) · Kitten food · Cat hair · Accidents · Bigger buys. The first chip, "↻ Reorder", shows only the cards
  marked `data-runs` (what a cat uses up). **Every card has an address**, `shop.html#<id>`, for a Story link or a video
  description, ringed on arrival: `carrier` `day-one-litter` `bowl` `scratch-pads` `pee-pads` `wipes` `scoop` · `net` ·
  `hop-in` `covered-box` `steel-box` `auto-litter-box` · `petcrux` `hipkoo` `foodie-puppies` · `kitten-pouches` `kitten-dry`
  `mother-babycat` `rc-kitten` · `lint-roller` `brush` `vacuum` `mop` · `mattress-protector` · `cat-tree` `camera`
  `feeder`. Don't rename one once a link carries it.
- **A guide can open with its own Short as a silent clip** (2026-10-23; the day-one guide first, 2026-09-11):
  `figure.clip` under the byline, `<video data-clip … muted loop playsinline preload="none" controls>`, with
  `assets/clips.js` on the page. The script plays a clip once it is on screen and pauses it off screen, so a reader who
  never scrolls to it never downloads it; with reduced motion, Data Saver or no script, the poster stays and the controls
  play it. A clip has no audio track (the Shorts' music is licensed for YouTube only), stops before the Short's end
  cards, and stays under about 2 MB. A guide's full video is a still with a link out, like the home page's, never an embed.
- **`index.html` and `adopt.html` describe the same three steps and must keep agreeing.**
  Browse · Connect · Adopt, those names, that count, on both pages. They said three and five of
  the same process until 2026-09-15. If the process changes, change both or neither — the home
  page is a preview of the adopt page, not a separate claim.
  Since 2026-09-26 the home page draws them. Since 2026-11-07 it shows only the three steps, as the cat card's back
  does: the two "why" drawings and their sentence repeated the band's paragraph, so they came out (owner's yes).

- **`send-a-cat-form.html` is the one page that sends anything anywhere**, and `privacy.html` § "When you send us a cat with the form" says what happens
  to it. Change the two together. On the form itself: only photos, the area, one contact and the consent box are needed, and nothing else becomes required; the rest is asked kindly, never with "you can leave it blank"; the hints are fixed lines (`TIPS`, `WORDS`), chosen on the phone; no
  menu of sex, colour or breed; nothing about money; no promise of a reply or a time. It must never say a cat was sent unless the reply says so: with
  `ENDPOINT` empty it says the form is not switched on. Requests stay `text/plain` with no upload-progress listener, because the web app behind it
  can't answer a browser's OPTIONS check. What a visitor types is kept on their own phone until it is sent, then cleared.

- **New articles copy `article-template.html`**, follow the comments inside it, and get
  added to `sitemap.xml`.
- **Each guide shares with its own picture**, `assets/share/<page>.jpg`: 1200×630, its top photo or drawn card, its
  heading, and `catadoption.in` beside `@catadoption_pune`. A script kept outside this repo makes them, so a changed
  heading means remaking the card. One exception is `found-kitten-pune.html`. Its share title and
  `assets/share/found-kitten-pune-danger.jpg` say to check for danger first. Keep this separate card
  because the page heading alone omits the exception just below it. Skip this guide in bulk rebuilds.
  Keep each under 300 KB, because WhatsApp shows only a small thumbnail above that.
  `learn.html` and `shop.html` have one each too (2026-11-16), made by the same script, since their addresses travel in
  Stories and end cards. The medallion stays the picture for the other pages.
- **A guide's "Updated" date is its `sitemap.xml` `lastmod`**, shown in the byline and repeated as `dateModified` in the
  page's `Article` markup, because Google asks for the markup to match what the page shows. Move all three together, and
  only when the content changes, never to make a page look fresh. The byline's name links to `about.html`.
- **The palette and fonts in `assets/style.css` are locked decisions**, not defaults.
  Change them only on purpose.
- **How they are used is set by the tokens at the top of `assets/style.css`**: type sizes `--s-2` to `--s5`, the radii,
  the ink edge (`--edge`) and the hard shadow (`--lift`). A new size, radius or shadow goes into the tokens first or not
  at all. Cards carry a 2px ink edge, things you can press lift on a hard ink shadow, and each page's coloured top ends
  in a scalloped edge. Side notes sit in a dashed ink box (the shop's affiliate note and its cards' free versions left it on 2026-10-23), and
  dashed lines divide lists. The board is the exception: a long list people read to decide, so it keeps thin lines,
  no shadows and a flat top (`.page-hero--flat`). The cats' house (`cats-house.html`, its own `assets/house.css`) is the second exception: it was built
  separately, with a white top and its own type sizes, and the owner kept that look on 2026-11-15. Headings stay in Martel; Kalam belongs to the drawn pages and the drawings. The `.hl` highlighter
  goes on the words in a page heading that carry the answer, and a guide's heading keeps its exact words when it gets
  one, because its share picture carries the heading.
- **A page top's colour says which part of the site you are in:** sage for adopting (`adopt`, `adopter-form`,
  `send-a-cat`), periwinkle for care and the shop (`learn`, every guide, `shop`), sky for help now (`resources`,
  `found-kitten-pune`), butter for about and the fine print (`about`, `privacy`, `404`). No page top is yellow, because
  yellow means "act now" in the drawings. The shop is never butter, because butter is "the free version" on its cards.
  A guide's share picture takes its page top's colour, so a colour change means a new share picture too.
  The board (`adoptable.html`) is sage, with a sage closing block to match.
- **No Unsplash photo is left on the site.** The last, `hero-cat.jpg`, had been kept on `learn.html`'s adopting card as a
  fallback in case the kitten photo did not work out (the owner's call, 2026-09-15). It did work out, and on 2026-10-10 the
  card took her own kittens in the red bed, and the adopter-form card took her calico in place of the logo. Its two
  siblings went earlier: `cat-yawn.jpg` (a Scottish Fold in novelty sunglasses under the closing CTA,
  on a site whose argument is that indies equal any expensive breed) and `cat-closeup.jpg`, both
  retired on 2026-09-15 and replaced by the owner's own photos. The in-article
  photos (cat hair, accidents, kitten wet food, litter box, feeding strays) are licensed Adobe
  Stock, free-collection tier, each one logged privately.
- **Articles may carry a second photo now.** The 2026-09-10 rule was one image at the top, Medium's
  convention, the owner's ask — that is why `day-one-under-bed.jpg` was pulled out of the body. She widened
  it on 2026-09-15: a second image may be added when the existing one is good too. So
  the top image still leads; a second one earns its place by carrying an argument the text is
  already making, and it should be one of her own. Four went in that day (monsoon, day-one,
  cat-hair, netting). **Accidents** still has no photo of hers that fits, and a forced fit is worse than a
  stock photo that is on-topic. **Kitten wet food** got hers on 2026-10-10, her kittens at their bowls as the second
  image. It is a frame from a video and too soft to lead, so the stock photo stays on top until she shoots a still.
- **`assets/day-one-checklist.mp4` is silent on purpose.** It is the day-one page's hero, cut from the
  channel's Short; the Short's music is licensed for YouTube only, so the site's copy carries none. Since 2026-11-13
  it has no audio track at all (a silent one had been half its size) and plays on scroll through `assets/clips.js`.
  `assets/where-the-cats-are.mp4`, the map clip at the top of `about.html`, is silent for the same reason.
- **The drawings are a system, not decoration.** `assets/style.css` § THE SKETCHBOOK LAYER holds
  the ladder, the card deck and the line-art rules (ink strokes, no fill, red used only for
  prohibition), added 2026-09-12 so a page can be understood before it is read. Colour carries
  meaning there — periwinkle the situation, yellow act now, sage safe, sky wait and watch, butter
  the free version — so don't recolour a block for looks. Words inside a diagram stay live text,
  never drawn, so they can be selected, translated and found by search. `found-kitten-pune.html`
  is the first page built this way and `assets/found-kitten-card.svg` its drawn card image;
  `send-a-cat.html` is the second, with `assets/send-a-cat-card.svg`. A card file is an image, so the rule above doesn't reach it: an
  SVG shown as an image cannot load the site's fonts, and the send-a-cat card's words are drawn shapes for that
  reason. Don't turn them back into text. Six of its nine panel
  drawings are reused from the found-kitten set unchanged — the set is meant to be composed
  from, not redrawn per page.
  The home page's drawings come from the same library as the YouTube videos: what sits between an
  `art:` marker pair is generated from outside this repo, so an edit made here is overwritten on the
  next export. Their colour is multiplied, so each sits on its own white card, never straight on a
  coloured panel. The draw-on runs once, on reveal; with reduced motion or no script the drawing is simply there.
- **A screenshot of a message never carries a contact.** Only `assets/dm-format-redacted.jpg`
  is publishable; there is no unredacted twin in this repo and the board generator probes only the
  `-redacted` stem, so the unsafe path is closed rather than merely discouraged. **The reason is not
  that the sender objected** — they sent their number precisely so their cats would be seen. It is
  that the board retires a rescuer's contact when the cat is placed, and a screenshot cannot: it
  keeps republishing a stranger's phone number for as long as the page exists, after the purpose
  that justified it has ended, with nobody left who is watching for it. Labels stay legible
  (`Contact:`, `Insta ID:`) because a rescuer has to see that a contact is expected; the values
  never do. Same test for any future specimen — a review, a testimonial, a WhatsApp thread.

- **`adoptable.html` is generated, never hand-written.** A script builds it from the
  adoptable-cats sheet; edit it here and the next run overwrites you.
  The page carries its own styles and a small script: today's age on a card, a photo opened whole, Share,
  and a folded box that opens when a link points into it. With no script every link still works, and a photo
  opens as a plain file. A cat that has found a home stays on the page as a small tile, with none of its
  rescuer's details anywhere in the source. `assets/cats/thumbs/` holds small copies, written by the same build: a
  square for a closed cat, who keeps one photo, and two sizes of each open cat's photos, which the cards show. A tapped
  photo opens the full file. Taps on Call, WhatsApp, Instagram and Share are counted by name, and a tap that reaches for a
  rescuer also counts for that cat's card, never with a person or a number.
- **Built for slow phones (2026-12-23); keep these when changing the board or Home.** On a phone the first cat's photo
  loads alone and the script then lets the others in (`.cat-grid.go`); with no script they all load at once. Before, ten
  photos shared the connection and the first cat took about 11 seconds on a slow one, against about 2 now. Home asks Chrome
  to fetch the board's page early (`speculationrules`, eagerness `eager`: `moderate` never fired at phone size).
- **`cat-scratching-pune-flat.html` is generated too**, the article and its clickable scratcher scene
  (`<section id="cats-scratcher-house">`) from the private working copy. Its scene images in `assets/scratching/` are
  compressed copies of drawings kept outside this repo. The cats and scratchers share one scale, so a hand edit that
  resizes one of them breaks the size comparison the page exists for.
- **`cats-house.html` is the same scene as its own shop page** (`assets/house*.js`, `house.css`), reusing the
  `assets/scratching/` images and the same scale, set once in `assets/house-catalog.js` (cats at 32 px/cm). It is
  hand-maintained, not generated. The scratching article links to it with a picture doorway, which comes from the
  article's generator, so add or change that doorway there, not in the article's HTML.
  **Its doorways** on the home page's `.living` and the shop's Scratchers shelf (`.house-door`, 2026-11-07) are four stills
  (`assets/house-door/`) screenshotted from this page's own closer-look view, so they keep its scale; a change to the
  scene or catalogue means recutting them, never redrawing. They crossfade by CSS alone and hold the first still on
  reduced motion. On the shop the doorway is the Scratchers shelf, below Day one, with one text line to it in the banner,
  so the first screen still shows the first litter card. Its button is white there: the shop is never butter.

## Layout

`index` · `about` · `adopt` · `adopter-form` · `learn` (the care hub) · `shop` · `resources` (Emergency &
NGOs) · `send-a-cat` (the rescuer's door) · `send-a-cat-form` (the same door for someone not on Instagram; `noindex`, linked from `send-a-cat`) · `privacy` and the articles ·
`adoptable.html` (the board) · `blog.html` and `visit.html` (redirects; the Maps page merged into About on 2026-10-16) · `article-template.html` · `404.html`.
Twenty-four pages are in the sitemap (the shop since 2026-09-26; `visit` left it 2026-10-16; the scratching guide since 2026-11-03, the cats' house since 2026-11-06; the litter-box guide and the monsoon page since 2026-12-03, the monsoon half split out of the litter test); the template, the redirects and 404 deliberately are not.
**Short URLs** (2026-09-23): eleven one-line doorways — `/hair` `/clean` `/day-one` `/net`
`/kitten-food` `/litter` `/feeding` `/found` `/send` `/roti` `/cats` — each redirecting to its
page (`/cats` to the board, the rest to an article) with the campaign tag attached. They exist because a tagged URL is ~95 characters and a
Short's link is not tappable while the video plays, so it has to be *said* and typed. They are
`noindex` and out of the sitemap. ⛔ **Do not delete one once it has been spoken in a video** —
the video cannot be edited and the URL is burned into some of them.
⛔ **The same goes for any page whose address a video shows**: `adoptable.html`, `learn.html`, and every article a
Short's closing card names (`cat-hair-pune-flat.html` and the rest). Never rename or remove one.
`found-kitten-pune.html` and `send-a-cat.html` were noindex drafts until 2026-09-13 and are now
indexed like any other page.

---

*Operating records, decisions and working material for this site are kept privately and
are not part of this repository.*
