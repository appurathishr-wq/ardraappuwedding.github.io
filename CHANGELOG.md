# Appu & Ardra — Wedding Invitation: Change Log

Live page (private until shared): https://claude.ai/artifact/LvHe8zZ58Pnrj17kXwRtbE

---

## Reference studied

Source: https://hrishikesh-weds-anjana.inviteby.top/ (built by Invitestory)

- **Opening:** emerald mandala doors split open when guests tap a gold "HA" wax seal
- **Sections, in order:** marigold garland hero with couple photo → "The Couple" cards → countdown → photo gallery → "When & Where" card with a map → "Come bless our beginning" closing → music toggle
- **Palette:** ivory `#f8f3e8`, gold `#d4ae5c`, deep emerald `#1d4a35`, emerald ink `#0d241a`, rose-wine accent
- **Fonts:** Alex Brush (names), Cormorant Garamond (headings), Jost (body), Cinzel (numbers)
- **Effects:** falling petals, fade-in on scroll, background music

---

## Version 1: close match of the reference

- Rebuilt the full layout as a single self-contained HTML page with the same palette, fonts and section order
- Names changed to **Appu & Ardra**; seal monogram **AA**
- Date set to **06 · 02 · 2027 (Saturday)**
- Mandala doors and the marigold garland drawn as SVG (none of the original's image assets reused)
- Gold arch with an "A & A" monogram in place of the couple photo
- Groom and bride cards with placeholder parents' names and bios
- Live countdown to 6 Feb 2027, 10:00 AM IST
- "Add to calendar" button that opens Google Calendar
- Venue card and an illustrated map placeholder
- Closing section with the same English wording; falling petals
- Left out: photo gallery and music (no assets yet)

## Version 2: same feel, different look (current live version)

| Element | Version 1 | Version 2 |
|---|---|---|
| Palette | Emerald, gold, ivory | Deep wine `#5c1428`, kasavu gold `#c99a3e`, cream `#f7f0e1` |
| Opening | Tap the wax seal; mandala doors split | Tap a brass nilavilakku; the flame lights and the invite slides up |
| Fonts | Alex Brush / Cormorant / Jost | Pinyon Script / Marcellus / Playfair Display / Manrope |
| Pattern | Mandala | Diamond lattice, lotus, paisley |
| Section breaks | Gold lines | Kasavu-saree gold border bands |
| Top decoration | Marigold garland | Thoranam of mango leaves and marigold clusters |
| Couple photo frames | Circles | Arches |
| Countdown | Dark boxes | Light band with gold dividers |
| Date & venue | Rounded card | Ticket-style card with a wine date panel |
| Falling effect | Rose petals | Jasmine flowers |
| Wording | Same as reference | Adds "Appu weds Ardra" and "With the blessings of our families" |

## Version 3: illustration, Guruvayur temple and template details (current live version)

Built from your illustration and the `wedding_invitation` template (Wedding-Website-Updated.zip).

**Taken from the template**
- Full names: **Appu Rathish & Ardra Vinod**
- Fonts: **Cormorant Garamond** (headings), **DM Sans** (body), **Noto Serif Malayalam** (Malayalam). Pinyon Script kept for the script names.
- Our Story text ("From our first conversation over hot chocolate and lemon iced tea at French Toast…") and both bios
- Photos: groom portrait, bride portrait, Guruvayoor background, the hands illustration, the reception lakeside photo (resized to WebP)
- Map links (Google Maps searches) for Holy Convention Centre and Comet Hall. The template has no Guruvayoor map link, so none is added.

**Events**

| Date | Event | Time | Venue | Map |
|---|---|---|---|---|
| Sat 6 Feb 2027 | ഗുരുവായൂർ കല്യാണം (Guruvayoor Kalyanam), മകരം 23, 1202 | Muhurtham 5:00–5:30 AM | Guruvayoor | — |
| Sat 6 Feb 2027 | The Wedding | 11:30 AM–12:00 PM | Holy Convention Centre, Vypin, Kochi | [Link](https://www.google.com/maps/search/?api=1&query=Holy+Convention+Centre%2C+Vypin%2C+Kochi%2C+Kerala%2C+India) |
| Sun 7 Feb 2027 | Wedding Reception | 5:00 PM | Comet Hall, Al Saj Convention Centre, Kazhakuttam, Trivandrum | [Link](https://www.google.com/maps/search/?api=1&query=Comet+Hall%2C+Al+Saj+Convention+Centre%2C+Kazhakuttam%2C+Trivandrum%2C+Kerala%2C+India) |

**Design changes**
- Palette moved to the illustration's cream paper `#fbedd9`, with wine `#6e1b2a` and gold `#b8862f`
- Opening: cream lamp screen with the names in English and Malayalam (അപ്പു & ആർദ്ര); tap the brass lamp to open
- Hero: the hands illustration fills the first screen, with "Appu weds Ardra" and the date in the empty space at the top
- New hand-sketched **Guruvayur temple** drawing (tiered copper-roof gopuram, side mandapams, golden dhwajastambham, deepasthambham with lit lamps, coconut palms), placed in 5 spots:
  1. bottom of the opening screen
  2. faint watermark behind "Meet the couple"
  3. header of the celebrations overview
  4. full-colour skyline above the footer (the watermark on the Wedding ticket card was dropped in 3.2, when the illustration became that section's background)
- Real portraits in gold arch frames
- Countdown now runs to the first muhurtham (6 Feb, 5:00 AM IST) on a wine band
- Celebrations overview with 3 tappable cards that jump to each event
- Guruvayoor section: the full temple photo, with an arch-shaped Malayalam card on top
- Wedding section: ticket card with **View location** and **Add to calendar**
- Reception section: the lakeside couple photo, with white text, **View location** and **Add to calendar**
- An **Add to calendar** link for each event (Google Calendar, correct times and places)
- Falling jasmine kept

**Left out (no files in the template yet)**
- Gallery / Memories: the photos the manifest points to (engagement, family, us) aren't in the zip
- Music: `assets/music/krishna-flute.mp3` isn't in the zip

**To check:** the template's README lists the Holy Convention Centre event as **Friday 5 Feb**, but its page shows **Saturday 6 Feb**. I used Saturday 6 Feb, from the page.

---

## Version 3.1: mobile fixes

- Guruvayoor section: the full temple photo now shows on phones, with the Malayalam card just below it (before, the card covered the temple and the couple)
- Reception section: darker shading behind the text, so "Wedding Reception" and the venue are easy to read over the lake photo

---

## Version 3.2: Wedding and Reception on the illustration

- The hands illustration is now the background for the **Wedding** and **Reception**, together as one continuous scene
- Extended the illustration's plain paper area upward (941×1672 → 941×2572, `assets/wedding-bg.webp`) so it covers both events without stretching the artwork
- Layout from top to bottom: Wedding card → "The celebrations continue" → Reception card → the joined hands → the seated couple at the bottom
- The Reception now uses the same ticket-style card as the Wedding, with View location and Add to calendar
- Hero now uses the lakeside couple photo (it was the illustration before), so the illustration isn't repeated
- Removed the small "request the pleasure of your company" line from the hero (unreadable over the photo)
- Removed `assets/hero.webp`, which the page no longer uses

---

## Version 3.3: new first screen and redrawn temple

**First screen ("Appu weds Ardra")**
- No background photo; modelled on the hero style you shared
- Deep wine radial background with a fine gold dot pattern
- Marigold thoranam: swags of marigolds, mango-leaf clusters, hanging jasmine strands ending in marigolds
- Gold names, "06 · 02 · 2027", "Guruvayoor · Kerala"
- **Couple cutout** at the bottom: Appu and Ardra holding hands in kasavu with their garlands, cut from the Guruvayoor photo with the background removed, with a soft gold glow behind (`assets/couple-cutout.webp`)
- Lakeside photo no longer used; `assets/reception.webp` removed

**Guruvayur temple drawing, redrawn**
- Watercolour-style shading (gradients instead of flat fills), soft sunrise halo behind
- Two-tier gopuram with curved, upturned eaves, copper-tile texture and gold ridge lines
- Front gable (mukhappu) with gold trim, five golden kalasam finials, small bells under the eaves
- **Vilakkumadam**: rows of glowing lamps along the temple wall and upper storey
- Laterite base and steps, gold-framed arched doorway, wooden pillars
- Deepasthambham with 15 tiers of glowing flames; golden dhwajastambham with bands and bells
- Fuller coconut palms on both sides
- Still appears in the same places: opening screen, behind "Meet the couple", celebrations header, closing skyline

---

## Version 3.4: mel mundu removed

- Removed the kasavu shawl (mel mundu) draped over Appu's left shoulder in the couple cutout
- Filled in the area with his plain shirt (curved hemline continued) and the dhoti below, colour-matched and blended into the surrounding fabric
- The original cutout with the mel mundu is kept as a backup (`couple-cutout-with-mundu.webp`) in case you want it back

---

## Version 3.5: new couple photo on the first screen

- Replaced the first-screen cutout with your new photo: Appu in his navy sherwani, Ardra in her embellished lehenga, both facing the camera
- Background removed with a person-segmentation model so the sheer lehenga stays solid (a general model made it see-through)
- Framed from head to knees, like your example, with a soft fade at the bottom and the gold glow behind
- Outfits not changed: swapping them for a churidar and shirt-with-jeans would need an AI image-generation tool, which isn't available here
- The earlier Guruvayoor cutouts (with and without the mel mundu) are kept as backups

---

## Version 3.6: round portraits, Guruvayoor background, illustration from the Wedding

- **Meet the couple:** simple round portraits with a gold ring, cropped to head and shoulders so both faces are clear (`appu-circle.webp`, `ardra-circle.webp`)
- **Guruvayoor Kalyanam:** the temple photo is now the full section background; the Malayalam card sits over the sky, with the temple and the couple visible below it
- **Wedding + Reception:** the illustration now starts at the Wedding section. It's split into two layers: the joined hands, scaled to run behind both events from the top, and the seated couple anchored at the bottom (`wr-hands.webp`, `wr-couple.webp`)
- Removed unused files: `appu.webp`, `ardra.webp`, `wedding-bg.webp`

---

## Version 3.7: overview removed, night-ballroom Reception

- Removed the "Three beautiful moments" celebrations overview (with its event cards and temple drawing); the page now goes straight from the countdown into Guruvayoor Kalyanam
- **Wedding:** has its own section again, with the full hands illustration behind it and the seated couple at the bottom (`wedding-illustration.webp`)
- **Reception:** new section on your night-ballroom illustration (`reception-night.webp`): chandeliers at the top, the date and venue on a frosted navy card with gold trim, gold View location and outlined Add to calendar buttons, and the dancing couple at the bottom
- Removed unused files: `wr-hands.webp`, `wr-couple.webp`
- The temple drawing still appears on the opening screen, behind "Meet the couple" and above the footer

---

## Version 3.8: pastel Reception

- Recoloured the ballroom illustration (`reception-pastel.webp`):
  - dark navy night sky → soft blush pastel, lighter under the spotlight
  - bride's purple gown → butter-yellow gown (folds, sparkles and gold lines kept)
  - groom's black suit → ivory suit, tie → soft gold
  - dark arches and bead strings → soft rose-taupe; corner flowers now mauve
- The couple were cut out first, so the background, gown and suit were each recoloured on their own without bleeding into each other
- Reception text and card restyled for the light background: wine headings, gold labels, frosted ivory card, wine View location button and outlined Add to calendar
- Removed the unused `reception-night.webp`

---

## Version 3.9: white Jodhpuri suit, cream Reception

- Groom's outfit changed to a **white Jodhpuri (bandhgala) suit**: lapels, shirt and tie painted over with jacket fabric, a mandarin collar added, and a centre closure with six gold buttons
- Bride's butter-yellow gown kept (and fixed: a few gold flecks from the gown recolour no longer spill onto the suit)
- Reception background changed from blush pink to **cream**, lighter under the spotlight; arches and bead strings now a warm taupe
- Section background colour set to cream to match (`reception-cream.webp` replaces `reception-pastel.webp`)

---

## Version 3.10: mobile polish

Checked on 360×640, 360×740, 390×844 and 430×932 phones: no sideways scrolling, every section in order.
- **Meet the couple:** Appu and Ardra now side by side on phones (round portraits, names and bios in two columns), much shorter scroll
- **Wedding card:** the date column stays beside the details on narrow phones instead of stacking on top, so the card is about half as tall
- **Small labels** (Days, Venue, The groom, etc.) raised from 10 px to 11 px for readability
- **Guruvayoor card:** tidier wrapping of "Two hearts · one beautiful beginning"
- **Reception:** more space between the buttons and the dancing couple
- **Short phones:** first screen tightened (smaller names, less spacing) so more of the couple photo shows
- Slightly smaller section padding and headings on phones under 400 px wide

---

## Version 3.11: palm-leaf manuscript (ola) opening

Replaced the "tap the lamp" opening screen with a palm-leaf manuscript reveal, Malayalam only:
- **Closed:** a bundle of palm leaves between carved teak boards with brass studs, tied with a red thread and tassel, gently floating; a warm lamp-glow background with two lit brass nilavilakku in the corners; hint "തുറക്കാൻ സ്പർശിക്കുക"
- **On tap:** the thread unties and the tassel drops → the teak boards part → three palm leaves fan out → each line is inscribed onto its leaf with a glowing stylus:
  1. വിവാഹ ക്ഷണക്കത്ത്
  2. അപ്പു & ആർദ്ര
  3. മകരം 23, 1202
- Then the scene fades into the first screen (about 5 seconds in all; much quicker for visitors who have reduced motion turned on)
- Removed the English text and the temple drawing from the opening screen (the temple still appears behind "Meet the couple" and above the footer)

---

## Version 3.12: realistic thaliyola

Reworked the palm-leaf opening to match your photo of a real thaliyola:
- **Setting:** red silk cloth with soft folds, two lit brass nilavilakku
- **Closed bundle:** dark grained wooden boards with a tightly stacked leaf edge between them, tied with jute twine and a white cord, gently floating
- **Leaves:** slim aged-brown palm leaves with fibre texture, natural darker spots, worn edges and a binding hole near the right end
- **Opening:** the cords slip off, the boards lift away, and five leaves fan open from the right end; a red cord with a tassel threads through all the binding holes
- **Etching:** a glowing stylus etches each line onto its own leaf: വിവാഹ ക്ഷണക്കത്ത്, മകരം 23, 1202, then അപ്പു & ആർദ്ര on the front leaf
- The fan is almost parallel with a slight tilt, so every line stays readable on a phone

---

## Version 4.0: card opening and scroll animations

**Opening:** replaced the thaliyola with a split-card opening in maroon and ivory
- Two deep-maroon doors with large ivory mandala line art and a gold seam down the middle
- "A wedding invitation" · "Appu & Ardra" in ivory, with an ivory wax seal reading **A&A** in maroon
- Tap the seal: it swells and fades, the doors slide apart, and the invitation appears

**Animations, modelled on the Kerala Sands template behind the reference invite:**
- **First screen entrance:** the garland drops in from the top, the names and date fade up in sequence, the couple rises into place
- **Scroll zoom on the couple photo:** as you scroll down the first screen, the photo zooms in (up to about 1.3×) and lifts slightly, while the names and garland drift up and fade
- **Portraits:** Appu's and Ardra's round photos zoom out into place as they scroll into view
- **Guruvayoor and Reception backgrounds:** slow zoom-out with a light parallax as you scroll past
- **Countdown:** numbers roll into place as they change
- **Section reveals:** headings, cards and buttons fade up one after another
- All motion turns off for visitors with reduced motion turned on

---

## Version 4.1: smooth join between Wedding and Reception

- Added a gold kasavu band between the Wedding and Reception sections, so the Wedding illustration ends cleanly and the Reception chandeliers hang just below it (before, the two pictures met with a hard cut)
- Reception side colour now matches the edges of its illustration (`#f0e4cf`)
- On screens wider than the pictures (tablets, laptops), the left and right edges of the Wedding and Reception illustrations fade softly into the side colour, with no hard vertical edges
- The Wedding illustration moved onto its own layer, so only the picture fades and the cards and buttons stay crisp

---

## Version 4.2: new Guruvayoor background

- Guruvayoor Kalyanam background replaced with your updated photo, in which Appu wears a plain shirt with no mel mundu, matching the first screen (`guruvayoor-v2.webp` replaces `guruvayoor.webp`)
- Same layout: the Malayalam card sits over the sky, the temple and couple show below, with the slow scroll zoom

---

## Version 4.3: background music, opens on the first screen

- **Music starts when guests tap the A&A seal** (that tap counts as the permission browsers need before playing sound) and loops gently in the background
- **Music button** (top right, gold equaliser bars) to pause or resume at any time; it appears after the card opens
- **Your own track:** put an MP3 at `assets/music.mp3` and it plays instead, no code changes needed
- **Until then:** an original composed piece plays, generated by the page itself (no file): a soft tanpura drone with a bansuri-style flute melody in raga Mohanam, with gentle reverb and a 3-second fade-in
- **Always opens on the first screen:** tapping the seal now scrolls to the top, so guests land on "Appu weds Ardra" even if the page reloaded part-way down

---

## Version 4.4: Spotify playlist, play/pause only

- Spotify support with **no visible player**: just the Music button (Play/Pause)
- Paste the playlist link into `SPOTIFY_PLAYLIST` near the bottom of `index.html` (or send it to Claude)
- With a playlist set: a hidden Spotify player loads, **autostarts when guests tap the A&A seal**, and the Music button plays or pauses it
- **Always sound:** if Spotify can't start within about 3.5 s (blocked by the browser, the network, or iPhone autoplay rules), the composed tanpura and flute music starts instead, and the button controls that
- Spotify limits: guests not logged into Spotify get 30-second previews; autostart works best on Android and desktop Chrome, while iPhones often block it (the fallback music then plays)
- Works on the hosted site and locally; the claude.ai preview blocks Spotify, so there you'll hear the composed music

---

## Version 4.5: playlist added

- Spotify playlist set: https://open.spotify.com/playlist/2XXz16z5IVHOQR4OUgdVuj (starts on the seal tap; Music button plays/pauses; composed music as fallback)

---

## Version 4.6: text updates and WhatsApp RSVP

- **Guruvayoor card:**
  - "ഗുരുവായൂർ കല്യാണം" now in italics (slanted, as the Malayalam font has no italic of its own)
  - അപ്പു and ആർദ്ര on separate lines with a small "&" between them
  - removed "A day to cherish · Appu & Ardra"
- **Venue name:** "Holy Convention Centre" → **"Holy Family Convention Centre"** on the card, in the map search and in the calendar entry
- **RSVP:** a green "RSVP on WhatsApp" button in the closing section, under "Kindly let us know if you can make it"
  - opens WhatsApp with a ready message: name, number of guests, and which events they'll attend
  - set the number in `RSVP_WHATSAPP` (country code + number, digits only, e.g. 919876543210); until then WhatsApp asks the guest to choose a contact

---

## Version 4.7: Meet the couple trimmed

- Removed the short descriptions under Appu Rathish and Ardra Vinod, and the line "Two families, one beautiful beginning"
- The section now ends with the round portraits, "The groom / The bride" and the names

---

## Version 4.8: RSVP number added

- WhatsApp RSVP now goes to +91 80783 78845 with the ready-made message

---

## Version 4.9: temple drawing removed from the footer

- Removed the large Guruvayur temple drawing above "Made with love · February 2027"; the closing section now ends with the names, dates and the maroon footer bar
- The faint temple watermark behind "Meet the couple" is still there

---

## Version 4.10: Vypin on the first screen

- First-screen place line changed from "Guruvayoor · Kerala" to "Vypin, Kerala"

---

## Version 4.11: Spotify preview handling

- **Why songs played for a few seconds and started abruptly:** Spotify gives listeners who aren't logged in only 30-second previews, usually cut from the middle of the song, and the page can't control Spotify's volume to fade it in
- **Fix:** when Spotify reports a preview (track length of 30 s or less), the page pauses Spotify and plays the full-length backup music instead (`assets/music.mp3` if present, otherwise the composed tanpura and flute piece). Logged-in Spotify listeners still hear the full playlist
- Spotify now gets up to 5 s to start (it was 3.5 s), and buffering counts as starting, so a slow connection no longer triggers the backup by mistake
- Spotify and the backup music can no longer play at the same time

---

## Version 4.12: RSVP screen

- The RSVP button in the closing section now opens its own screen (slides up on phones, centred on larger screens) in maroon and ivory, with:
  - **Your name** (required)
  - **Attending:** Joyfully accepts / Regretfully declines
  - **Number of guests** (including the guest), − / + buttons, 1–20
  - **Functions you'll attend:** ഗുരുവായൂർ കല്യാണം, The Wedding, Wedding Reception (each with date, time and place; all ticked by default)
  - **A note for the couple** (optional)
- Choosing "Regretfully declines" hides the guest count and the functions
- **Send on WhatsApp** opens a chat with +91 80783 78845 with a neatly formatted reply, for example:
  ```
  💐 RSVP — Appu & Ardra's Wedding
  Name: Meera Nair
  Attending: Yes, joyfully accepts
  Number of guests: 3
  Functions: Wedding, Reception
  Note: So happy for you both!
  ```
- Checks before sending: the name is required, and at least one function must be chosen when attending
- Close with ×, by tapping outside, or with Esc; no phone-number field (as requested)

---

## Still needed from you


- [ ] Confirm the Wedding date: 5 Feb or 6 Feb 2027
- [ ] Gallery photos (engagement, family, couple), if you want a Memories section
- [ ] The Krishna flute MP3, if you want background music
- [ ] Check that both Maps searches land on the right pins

## How to edit

- Event times and places for the calendar links: the `EVENTS` object at the top of the `<script>` in `index.html`
- Photos: the `assets/` folder (`hero.webp`, `guruvayoor.webp`, `reception.webp`, `appu.webp`, `ardra.webp`)

## Making it public

1. **Claude share link:** use the Share menu on the page and turn on the public link.
2. **Free custom address:** upload the HTML to Netlify Drop, GitHub Pages, Vercel or Cloudflare Pages (gives something like `appu-weds-ardra.netlify.app`). A domain of your own costs about ₹100–800 a year.
3. **Paid invite service:** Invitestory (the service behind the reference invite) or a similar platform.
