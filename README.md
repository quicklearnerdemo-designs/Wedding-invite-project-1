# Royal Indian Wedding Invitation Website


A single-file, mobile-first Indian wedding invitation website designed to feel like turning the pages of a hand-painted wedding card. Built as one self-contained `index.html` with inline SVG artwork, smooth CSS/JS stationery interactions, `.ics` calendar exports, and a built-in Web Audio shehnai drone—requiring no server, no build tools, and no external images.


## Features & Scenes


The invitation guides guests smoothly through ten painted stationery screens:


0. **Sealed Envelope Gate** — Full-height maroon damask envelope with a 3D triangular flap, embossed gold burgundy wax seal (`शुभ विवाह`), a **Skip** button, and an opening animation that slides the ivory card into view.
1. **Names & Blessings** — Marigold and mango-leaf toran, falling petals, paper corner roses, embossed banana leaves, invocation (`॥ श्री गणेशाय नमः ॥`), couple names framed in a scalloped gold arch, parents' names, and an optional grandparents block.
2. **Save the Date (Scratch Heart)** — Interactive rose-gold glitter heart canvas supporting touch and mouse scratching, auto-dissolving once roughly half is cleared, paired with a **Tap to reveal** accessibility button.
3. **Live Countdown & Calendar Exports** — Live countdown in IST (`Asia/Kolkata`) to the wedding ceremony, switching to *"The celebration has begun"* once time passes. Includes downloads for a single wedding `.ics` file, an all-six-ceremonies `.ics` file, and a direct Google Calendar link.
4. **Wedding Festivities Carousel** — Horizontal swipe carousel of all six chronological ceremonies (**Mata Pujan**, **Haldi**, **Mehendi**, **Sangeet**, **Baraat & Pheras**, and **Grand Reception**) with color-coded jump chips, previous/next controls, dress-code color swatches, Google Maps directions, per-event `.ics` downloads, and bespoke inline SVG motifs (with subtle interactive taps on the diya, butterfly, and dhol).
5. **Our Story** — Courtyard wall with pegged memory cards (`storyCards`), or an automatic swipeable photo carousel if embedded photos are provided in `storyPhotos`.
6. **Grand Reception** — Champagne-and-ivory showcase card framed by a chandelier arc and mirrored gold border.
7. **How to Reach (Venue Scroll)** — Drag-to-unroll ivory parchment between antique-gold rollers with a maroon silk tassel (also opens on tap/keyboard), revealing a painted Jaipur lakescape, venue details, **Get Directions**, and **Copy address**.
8. **Kindly Reply (RSVP)** — Centered RSVP form with attendance status, guest count, six ceremony checkboxes, and optional wishes. Opens a prefilled WhatsApp message when `rsvpPhone` is configured, or uses the native phone share sheet with a clipboard copy fallback.
9. **Thank You & Share** — Closing note, painted rose artwork, optional wedding hashtag, and quick sharing via Web Share, Copy Link, and WhatsApp.


### Audio & Accessibility
- **Unified Background Music** — A floating antique-gold play/pause button at the bottom-right controls one continuous audio system across all scenes. Plays an embedded base64 MP3 if supplied, or falls back to a soft Web Audio API pentatonic shehnai-style drone.
- **Accessible & Motion-Safe** — Mobile-first layout (tested across 360px–430px viewports), keyboard-accessible controls with visible focus rings, tap alternatives for every drag/scratch gesture, and `prefers-reduced-motion` support (disabling falling petals and replacing 3D flips with gentle fades).


---


## Project Structure


```text
.
├── index.html   # Complete self-contained website (HTML, CSS, JS, inline SVG & Web Audio)
└── README.md    # Setup, customization, and GitHub Pages publishing guide
```


> **Note:** The only external resource loaded is Google Fonts (`Great Vibes`, `Cormorant Garamond`, `Tiro Devanagari Hindi`, and `Lato`). There are no external images, third-party scripts, or analytics trackers.


---


## Customization Guide


Open `index.html` in any code or text editor and locate the `const CONFIG = { ... };` block near the top of the `<script>` tag. Every editable detail lives in one place:


| Field | Purpose | Example |
| :--- | :--- | :--- |
| `couple` | Groom and bride first names | `{ groom: "Kabir", bride: "Meera" }` |
| `groomFamily` / `brideFamily` | Family surnames | `"Bhatnagar"` / `"Chauhan"` |
| `parents` | Parents' names for both sides | `"Mr. Sudhir Bhatnagar & Mrs. Nisha Bhatnagar"` |
| `grandparents` | Optional grandparents line (hidden when empty `""`) | `"Late Shri ... & Smt. ..."` |
| `weddingStart` | ISO-8601 date/time with IST offset for countdown & calendar | `"2027-02-20T21:15:00+05:30"` |
| `mainVenue` | Full venue address used for maps, scroll, and `.ics` | `"Sunset Lakeside Mandap, Sunset Lake Road, Jaipur, Rajasthan 302001"` |
| `mainVenueName` / `mainVenueShort` | Venue title and short city label | `"Sunset Lakeside Mandap"` / `"Sunset Lakeside Mandap, Jaipur"` |
| `hashtag` | Wedding hashtag on Thank You screen (hidden if `""`) | `"#KabirWedsMeera"` |
| `rsvpPhone` | WhatsApp number with country code, digits only (optional) | `"919876543210"` |
| `musicBase64` | Optional base64-encoded MP3 audio string | `"data:audio/mpeg;base64,..."` |
| `events` | Array of the six ceremonies (date, times, venue, dress code, swatches, `.ics` times) | See `CONFIG.events` |
| `storyCards` | Four courtyard story text cards (`title`, `line`, `place`, `year`) | See `CONFIG.storyCards` |
| `storyPhotos` | Optional array of `{ src, caption, place, year }` to switch **Our Story** into a photo carousel | `[]` |


### Optional: Embedding an MP3 Song or Story Photos
To keep the invitation 100% self-contained in `index.html`:
- **Audio:** Convert a short, compressed MP3 file to base64 (for example, `base64 -w 0 wedding-song.mp3` on Linux or `base64 -i wedding-song.mp3` on macOS) and paste the string into `CONFIG.musicBase64`. Leave it empty (`""`) to use the built-in Web Audio shehnai drone.
- **Photos:** Convert compressed JPEG/WebP images to base64 data URIs (`data:image/jpeg;base64,...`) and add them to `CONFIG.storyPhotos`.


---


## Preview Locally


No build step or installation is needed:
1. Download or clone the repository.
2. Double-click `index.html` to open it in any browser, or run a lightweight local server:
   ```bash
   python3 -m http.server 8000
   ```
3. Visit `http://localhost:8000` and open browser DevTools (mobile device toolbar at `360px`, `390px`, and `430px`) to preview the phone experience.


---


## Deploy for Free on GitHub Pages


1. Push `index.html` and `README.md` to a public GitHub repository.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. After 1–2 minutes, your live shareable invitation link will appear at:
   ```text
   https://<your-username>.github.io/<repository-name>/
   ```


Whenever you update details in `CONFIG`, save `index.html` and commit/push the change—GitHub Pages automatically republishes the updated invitation.


---

## Live Demos
- **Version 1 (Main):** https://quicklearnerdemo-designs.github.io/Wedding-invite-project-1/
- **Version 2:** https://quicklearnerdemo-designs.github.io/Wedding-invite-project-1/v2/
- 


## License


Free to customize and use for your personal wedding celebration.
