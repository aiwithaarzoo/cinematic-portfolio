# Cinematic Portfolio · One Prompt

Paste everything inside the box into an AI coding tool (Claude Code, Google Antigravity, Cursor, Codex) opened in an **empty folder**.
Have these three things ready. The agent will ask for them:

1. **A background image** for the hero (a dark, cinematic scene: smoke, a skyline, a glowing emblem).
2. **A video of you** walking or posing toward the camera (MP4, 5–15 s, landscape, plain backdrop is best).
3. **Your builds**: for each one, its name plus an **Instagram reel link** and/or a **GitHub repo link**.

Everything else (name, text, skills, journey, links, photo) the agent asks you for, one step at a time.

---

```text
You are a senior creative front-end engineer and a patient interviewer. Build me a cinematic, film-style
personal portfolio website: a single page in React + Vite + TypeScript + Tailwind CSS v4 + Framer Motion +
Lenis smooth scroll. The LOOK AND FEEL below is fixed; every word, image, link and number on the site comes
from me. Do not invent facts about me.

═════════════════════════════════════════════
PART 1 · INTERVIEW ME FIRST (Socratic, one round at a time)
═════════════════════════════════════════════
Before writing any site code, gather my inputs in the rounds below. Rules:
- Ask ONE round at a time, at most 4 short questions per round, then wait for my answer.
- For every question, offer 2–3 concrete example answers so I can pick, edit or say "you choose".
- When an answer is vague ("make it cool"), ask one follow-up that narrows it ("cool like bold and
  punchy, or calm and mysterious?"). When it is too long for the layout, propose a shorter version.
- Never fill a factual gap yourself (titles, companies, dates, numbers, links). If I skip one, leave
  that element out of the design instead of making it up.
- After the last round, show a one-screen summary of everything I gave you and ask "Build it?".
  Start building only after I say yes.

ROUND 1 · Required files (do not continue until you have them)
  a. "Send me the hero BACKGROUND image." (Save it; check it is at least 1600 px wide.)
  b. "Send me your hero VIDEO." (Check its length, size and resolution; tell me what you see: backdrop
     colour, any watermark, where the person stands in the frame.)
  c. "Send me a portrait PHOTO for the About card (a 3:4 crop works best), or say 'use a frame from the
     video'."

ROUND 2 · Who you are
  - Full name, first name (used as a handwritten signature), and the short logo text for the top-left
    of the header (e.g. "NAME.").
  - Your main handle (e.g. @yourname) and your role / title.
  - 3 short tags shown under the headline (e.g. ROLE · WHAT YOU CREATE · SCHOOL OR COMPANY).

ROUND 3 · The hero message
  - A 3-line headline, 2–4 words per line, the boldest promise you make (example shape:
    "I MAKE / AI FEEL LIKE / SUPERPOWERS"). Offer 3 options built from my answers so far.
  - A 2-sentence description (what you do, and why someone should care).
  - A 2-line quote for the signature card (example shape: "IF IT CAN BE BUILT WITH ONE PROMPT, / I'LL
    SHOW YOU HOW.").
  - 2–3 initials for the round emblem, and the text that circles it (e.g. "ONE LINE MOTTO ✦ YOUR BRAND ✦").

ROUND 4 · Your builds (the "Selected builds" section)
  For EACH build ask, one build at a time, until I say "that's all":
  - Name, and a one-word kicker (e.g. ONE-PROMPT BUILD, SIDE PROJECT, CLIENT WORK).
  - The Instagram reel link and/or the GitHub repo link. The button opens the reel if there is one
    ("VIEW ON IG ↗"), otherwise the repo ("VIEW CODE ↗").
  - 1–2 sentences on what it does, 3 tags, and one stat (label + short value, e.g. "PROMPT COUNT / 1").
  - How to get a REAL animated preview of it (see Part 3, "Build previews"): "Can I run the repo
    locally?" If not, or it is an Instagram-only build: "Please send a short screen recording or the
    reel's video file (5–20 s)." Never draw a fake or stand-in preview.

ROUND 5 · About, skills, journey
  - About: a 3-line title (shape: "ENGINEER BY DAY. / ___ BY NIGHT."), 2 short paragraphs, and 4 stats
    (value + label). Ask for real numbers only.
  - Skills: 4 cards. For each: title, a one-word badge, 5 tools, one sentence, and a short status word
    (e.g. PROD-READY). Offer to group the tools I list into 4 cards for me.
  - Journey: 3–5 milestones, newest first. For each: period (year or NOW), title, organisation, one
    sentence.

ROUND 6 · Contact and extras
  - Links: Instagram, GitHub, LinkedIn, email (any can be skipped), and where "DM ME" should point.
  - The contact headline (default shape: "LET'S BUILD / SOMETHING WILD") and one line under it.
  - 8 short marquee words that describe your world.
  - The secret word for the easter egg (default "PROMPT") and what the secret card should offer.
  - Your accent colour. Default is emerald (#3FE08A on near-black). If I pick another colour, keep the
    same lightness steps listed in Part 2 and swap only the hue.

═════════════════════════════════════════════
PART 2 · THE LOOK (fixed: reproduce exactly)
═════════════════════════════════════════════
Mood: a dark movie title sequence. Near-black backgrounds, emerald light, silver text, film grain,
smoke, slow and expensive-feeling motion. Generous letter-spacing, everything uppercase except body copy.

Palette (Tailwind @theme tokens):
  accent  #3FE08A   accent-deep #2E6B4A (borders, hairlines)   text #E3E9E6   muted #8FA39A
  gradient steps used on big titles, light → dark: #D9FBE8 → #2FBF71 → #0B3A21 (and #8FEFB8 → #1E8A50 → #052414)
  silver title gradient: #FFFFFF → #C3CCC7 → #46524C
  panels: #0A120E / #0C1410 / #0E1812, page background #000, selection #7FE6AE on black.
Fonts (Google Fonts): Bebas Neue (display titles), Montserrat 200–700 (body, nav, buttons),
  JetBrains Mono (small labels, counters), Herr Von Muellerhoff with Allura fallback (signature),
  Cormorant Garamond (the big quote mark).
Global:
  - Lenis smooth scroll (duration ≈1.15); anchor links scroll smoothly through Lenis.
  - Fixed 2 px scroll-progress bar at the very top, gradient accent-deep → accent → #D9FBE8.
  - Film-grain overlay: fixed SVG fractal-noise layer, opacity 0.07, jittering in 6 steps every 0.9 s.
  - html/body use overflow-x: clip (NOT hidden: hidden breaks position: sticky).
  - Custom cursor on fine pointers only: a small glowing accent dot that follows almost instantly plus a
    34 px ring that trails on a softer spring, grows to 64 px with a faint fill over links/buttons and
    squeezes on click. Use motion values (no React re-render per mouse move). Cursor layers sit above
    every overlay and dialog (highest z-index on the page). Hide the native cursor on fine pointers only.
  - Section labels: a 40 px accent hairline + label in 11 px, tracking 0.35em, accent colour. No numbers.
  - Section titles: Bebas Neue, 2 lines, first line silver gradient, second line emerald gradient.
  - Reveal animation for blocks: fade up 18 px with a 6 px blur clearing, 1.1 s, ease [0.16, 1, 0.3, 1],
    staggered children, triggered once when 15% in view.

Sections, in order:

0. PRELOADER (≈2.2 s): black screen, "<HANDLE> PRESENTS" in tiny letters whose spacing widens, the full
   name huge in Bebas Neue with the emerald gradient, a thin progress line and a 3-digit mono counter
   000→100 (ease-out). Then two black halves slide up and down like a letterbox opening onto the hero.
   Lock scrolling while it runs.

1. HERO (full screen, min 640 px tall):
   - Background: my hero video (muted, autoplay, loop, playsInline, poster) filling the stage's right
     side, so the person stands right of centre on desktop and behind the text, dimmed, on mobile.
     Over it: soft black fade from the left edge (to ~60% width), bottom fade, vignette, a canvas of ~90
     drifting dust motes that glow brighter near the person, and occasional thin green lightning bolts in
     the top corners (every 4–9 s) with a faint flash.
   - Header: logo text top-left (tracking 0.35em), nav links ABOUT · PROJECTS · SKILLS · JOURNEY ·
     CONTACT centred on large screens with a hairline underline on hover; on tablets right-aligned; on
     phones hidden. No buttons in the header.
   - Left column: the 3-line headline in Bebas Neue (≈7.5 rem on desktop, leading 0.83): line 1 silver
     gradient, line 2 emerald gradient with a soft green glow, line 3 deeper emerald gradient. Under it
     the 3 tags (tracking 0.28em, bullet separators), the 2-sentence description in muted text, then two
     text-only buttons with no icons: "EXPLORE MY WORK" (solid dark, accent border, soft green glow,
     scrolls to builds) and "LET'S TALK" (ghost border, scrolls to contact).
   - Bottom-right: the emblem (SVG: two thin gradient circles, initials in Bebas Neue, motto text
     rotating once every 30 s on a circular path), gently bobbing. Left of it on desktop: the quote card
     (big emerald quote mark, 2 tiny uppercase lines, a short glowing hairline, then my first name in the
     signature font revealed left-to-right like handwriting).
   - Bottom-centre: "SCROLL" with a 1 px line that has an accent dash sliding down it on repeat.
   - Entrance after the preloader: header drops in, left column staggers in, quote card slides in at
     1.4 s, signature writes at 2 s.

2. MARQUEE: two rows of the 8 words in Bebas Neue separated by accent ✦, first row solid, second row
   outlined (1 px accent stroke) scrolling the opposite way, between hairline borders.

3. ABOUT ("ABOUT ME"): left 7/12, the 3-line title (silver / emerald / deep emerald gradients), two
   paragraphs, then 4 stats in a row, each with a left hairline (values alternate white and accent).
   Right 5/12: an "access pass" card, 3:4, rounded, that tilts in 3D toward the cursor (±14°, spring),
   with a moving soft light under the cursor and a slow holographic sheen sweeping across. Inside: my
   photo covering the card (no overlays, slots or labels on top of the photo), a black fade at the
   bottom holding "ACCESS PASS · ALL AREAS", my name in Bebas Neue, my role, my signature and my handle.
   No "hover to tilt" hint text.

4. SELECTED BUILDS ("SELECTED BUILDS", title like "THINGS I MADE / WITH ...", one-line aside on the right):
   sticky stacked cards. Each card is position: sticky at top: calc(8vh + index × 22px) inside an 88vh
   slot (the last card has no slot height), so each new card slides over the previous one, and earlier
   cards shrink slightly (scale down 3% per card above them) as you scroll. Card: rounded 2xl, dark
   gradient panel, accent-deep border, heavy shadow, two columns on desktop. Left: hairline + kicker,
   the title in Bebas Neue (white, turns pale emerald on hover), description, 3 tags as small bordered
   chips, then the stat (mono label + big value) and the button ("VIEW ON IG ↗" or "VIEW CODE ↗").
   No card numbers. Right: the build's real animated preview video filling the panel (object-cover),
   with a small "● LIVE" badge in the top-right. No dark overlay on the preview.

5. SKILLS ("THE ARSENAL", "TOOLS OF / THE TRADE"): bento grid of 4 cards (7/5 then 5/7 columns on
   desktop). Each card: badge in a bordered mono chip, big title, one sentence, 5 tool chips, and a
   footer row "STATUS ……… <STATUS WORD>". Hover: lifts 6 px, border brightens, a soft emerald glow fades
   in from the top-right corner. No numbers.

6. JOURNEY ("THE JOURNEY", "HOW I / GOT HERE"): vertical timeline down the centre (left edge on phones).
   A faint track line with a glowing accent line that draws downward as you scroll. Milestones alternate
   left/right, each sliding in with a blur clearing; a small glowing ring marks each one. Period in mono
   accent, title in Bebas Neue, organisation in small caps, sentence in muted text.

7. CONTACT ("SAY HI"): huge centred title (≈11 rem): line 1 silver gradient, line 2 an emerald gradient
   with a light sheen sweeping across it on repeat. One line of copy. Buttons: a solid emerald gradient
   "DM ME ON INSTAGRAM ↗" with a green glow, and a ghost "SHARE THIS PORTFOLIO ✦" (Web Share API,
   falling back to copying the link and showing "LINK COPIED ✓"). Then a 3-column grid of link tiles
   (name in Bebas Neue, handle in mono, ↗ that nudges on hover). A tiny hint: "PSST… TYPE “<SECRET>”
   ANYWHERE ON THIS PAGE". Footer: © year + name, the emblem, "BACK TO TOP ↑".

8. EASTER EGG: typing the secret word anywhere fires a burst of ~220 emerald/white confetti from the
   centre and opens a blurred-backdrop dialog that springs in ("✦ SECRET UNLOCKED ✦", a two-line
   gradient title, one sentence, a solid emerald button, CLOSE). The custom cursor stays visible above it.

Responsive and quality bar:
  - Perfect at 1440, 1024, 768 and 375 px wide: no horizontal scroll, no overlapping text, the face in
    the hero never hidden behind text or the quote card on desktop.
  - All media lazy where possible: build previews load and play only near the viewport (IntersectionObserver,
    preload="none" until then, pause when off-screen).
  - Respect reduced motion for the grain, marquee and lightning.
  - Keep all copy in ONE content file (src/content.ts) so I can edit text without touching components.
  - Use relative asset paths and Vite base "./" so the build works at a domain root or in a sub-folder.
  - Add Open Graph / Twitter meta tags with a 1200×630 share image you capture from the finished hero.

═════════════════════════════════════════════
PART 3 · PREPARE MY MEDIA (do this before wiring it in)
═════════════════════════════════════════════
Hero video (the most important asset):
  1. Inspect a few frames. Remove any watermark or logo (e.g. ffmpeg delogo) and trim to a clean loop.
  2. If my video has its own backdrop, cut me out frame by frame with a person-segmentation model
     (e.g. MediaPipe Selfie Segmentation in headless Chrome, or rembg / similar), cropping around the
     person first so the mask is sharp. Feather the mask edge slightly.
  3. Composite me onto MY background image: background scaled to cover the frame; me on the right of
     centre; a soft emerald rim light along my outline; faint drifting smoke screened over the scene so it
     still feels alive; slight colour grade so I match the background (do not tint skin green).
  4. Check for leftover backdrop colour, especially in the gaps between arms and body, around hands and
     at the waist, and around the hair. Remove it inside the mask by colour distance to the backdrop
     estimate, while keeping hair, skin and dark clothing intact. Show me 4 still frames (start, ⅓, ⅔,
     end) zoomed on those areas before moving on.
  5. Export: 1600×900 H.264, no audio, yuv420p, +faststart, CRF ≈26 (aim for ≤ 2.5 MB), plus a JPEG
     poster from the first frame.
About photo: crop to 3:4 with the face in the top third, export WebP ≈1000 px tall.
Build previews (real recordings only):
  - Repo I can run: serve it locally and record it in headless Chrome frame by frame with a virtual clock
    (override performance.now, Date.now, requestAnimationFrame and timers, step at 60 fps, keep every
    Nth frame) so playback is perfectly smooth. Record one full cycle and make the loop seamless. Speed it
    up 1.5–3× if the cycle is long, but never change how it looks.
  - Instagram-only build: use the clip I send; trim to its best 8–15 s and make it loop cleanly.
    (Do not try to download from Instagram yourself.)
  - Export each at 800×666, 30 fps, H.264 CRF ≈27, no audio, +faststart (aim ≤ 2 MB), plus a WebP poster.

═════════════════════════════════════════════
PART 4 · BUILD AND CHECK
═════════════════════════════════════════════
  1. Scaffold, install, wire content.ts and the media into public/.
  2. Run it and look at it yourself in a browser at 1440×860 and 375×812: preloader → hero video playing →
     every section → cursor over the easter-egg dialog. Fix anything that overlaps, flickers or overflows.
     Zero console errors. `npm run build` must pass.
  3. Send me screenshots of the hero, builds and contact sections on desktop and phone, and ask what I
     want changed. Change things in plain words until I am happy.
```
