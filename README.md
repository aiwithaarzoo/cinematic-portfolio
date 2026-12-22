# 🎬 Cinematic Portfolio

A personal portfolio that plays like a **movie title sequence**. A letterbox intro counts to 100 and
opens onto a full-screen hero: I walk toward the camera in front of a glowing emerald emblem, with
drifting smoke, dust in the light and the odd flash of green lightning. As you scroll, my builds stack
up like film cards and play their real animations. A glowing cursor follows you around, and there's a
secret word hidden somewhere on the page.

React + Vite + Tailwind CSS + Framer Motion + Lenis smooth scroll. All the text lives in one file, so
you can make it yours without touching the components.

Follow [@aiwithaarzoo](https://www.instagram.com/aiwithaarzoo/) on Instagram for more AI builds like this.

---

## Make your own in 3 steps

Three prompts take you from nothing to your own cinematic portfolio. Do them in order: steps 1 and 2
make the two files that step 3 asks for.

| Step | Prompt | Use it in | You get |
|---|---|---|---|
| 1 | [`STEP_1_CINEMATIC_BACKGROUND_PROMPT.md`](STEP_1_CINEMATIC_BACKGROUND_PROMPT.md) | ChatGPT (image generation) | The 16:9 hero background: a ruined city, emerald smoke and a giant glowing emblem |
| 2 | [`STEP_2_CINEMATIC_VIDEO_PROMPT.md`](STEP_2_CINEMATIC_VIDEO_PROMPT.md) | Google Flow (video generation) | A full-body video of you walking toward the camera |
| 3 | [`STEP_3_CINEMATIC_PORTFOLIO_PROMPT.md`](STEP_3_CINEMATIC_PORTFOLIO_PROMPT.md) | Claude Code, Antigravity, Cursor or Codex | The finished website |

**Step 1 · Background.** Paste the prompt into ChatGPT and download the image in 16:9 at the highest
size it offers. Regenerate until the left third is fairly dark and empty (the headline goes there) and
the emblem sits upper-right.

**Step 2 · Your video.** In Google Flow, attach a clear, full-length photo of yourself first, then paste
the prompt. Pick a take where your face and outfit stay the same the whole way and your whole body stays
in frame. Download it as MP4 in landscape (16:9).

**Step 3 · The website.** Open an empty folder in your AI coding tool and paste the prompt from the box
in the file. The agent asks you, a few questions at a time, for:
- the background from step 1 and the video from step 2 (it cuts you out of the video and places you on
  the background, keeping the smoke);
- a photo for the About card;
- your builds, each with its **Instagram reel** and/or **GitHub repo** link (and a screen recording if
  the agent can't run the build itself);
- everything else: name, headline, about, skills, journey and links.

It builds the site, checks it on desktop and phone, shows you screenshots, and changes anything you ask
for in plain words.

> The step 1 prompt asks for an **original** emblem with your initials, not the Avengers logo, so the
> background you make is your own (see Credits).

## 1. Run it in 2 minutes

You need [Node.js](https://nodejs.org) 20 or newer.

1. Download this repo (**Code → Download ZIP**, then unzip) or `git clone` it.
2. In a terminal, in this folder, run:
   ```bash
   npm install
   npm run dev
   ```
3. Open the address it prints (usually `http://localhost:5173`).

## 2. Make it yours

Everything you'd change is in **`src/content.ts`**:

| Section | What you set | Example |
|---|---|---|
| `profile` | Name, signature name, logo text, role, handle, hero video | `logo: 'NAME.'` |
| `hero` | The 3-line headline, tags, 2-line description, quote | `['I MAKE', 'AI FEEL LIKE', 'SUPERPOWERS']` |
| `socials` | Instagram, GitHub, LinkedIn, email (empty = hidden) | `email: 'hi@you.com'` |
| `marquee` | The 8 words that scroll between hero and About | `'AGENTS'` |
| `about` | 3-line title, 2 paragraphs, 4 stats | `{ value: '48+', label: 'AI tools in my stack' }` |
| `projects` | Your builds: title, kicker, text, tags, one stat, preview and reel link | see section 4 |
| `skills` | 4 cards: title, badge, 5 tools, one line, status word | `stat: 'PROD-READY'` |
| `journey` | Milestones, newest first | `period: 'NOW'` |

Images: replace the About card photo in `src/assets/` with your own (a 3:4 portrait works best).

## 3. Swap the hero video

1. Put your clip in `public/videos/hero.mp4` and a first-frame still in `public/videos/hero-poster.jpg`.
2. Best results: 1600×900, H.264, no audio, under about 2.5 MB, a clean loop, with you standing right of
   centre so the headline has room on the left.

```bash
ffmpeg -i my-clip.mp4 -vf scale=1600:900 -an -c:v libx264 -crf 26 -pix_fmt yuv420p -movflags +faststart public/videos/hero.mp4
ffmpeg -i public/videos/hero.mp4 -frames:v 1 -q:v 3 public/videos/hero-poster.jpg
```

If your clip has its own backdrop, cut yourself out and place yourself on your background image first
(step 3's prompt does this for you).

## 4. Add a build

1. Record the build's **real** animation and save it as `public/previews/<name>.mp4` (800×666, 30 fps,
   no audio, a few seconds that loop cleanly), plus a still `public/previews/<name>.webp`.
2. Add an entry to `projects` in `src/content.ts`:
   ```ts
   {
     title: 'My New Build',
     kicker: 'ONE-PROMPT BUILD',
     description: 'One or two sentences on what it does.',
     tags: ['Canvas', 'JavaScript', 'Generative'],
     metric: { label: 'Prompt count', value: '1' },
     preview: 'my-new-build',          // public/previews/my-new-build.mp4
     reel: 'https://www.instagram.com/reel/XXXXXXXXXXX/',
   },
   ```
3. The card's **VIEW ON IG** button opens the reel. The preview only loads and plays when the card is
   near the screen, so more builds don't slow the page down.

## Things to try on the page

| Do this | What happens |
|---|---|
| Move the mouse | A glowing dot leads and a soft ring trails behind; it grows over anything clickable |
| Hover the About card | The access pass tilts in 3D toward your cursor, with a moving light |
| Scroll through **Selected builds** | Each card slides over the last and the earlier ones shrink back |
| Type **PROMPT** anywhere | Confetti, and a secret card opens |
| **Share this portfolio** | Opens your phone's share sheet, or copies the link on a laptop |

## Credits

Fonts from [Google Fonts](https://fonts.google.com): Bebas Neue, Montserrat, JetBrains Mono,
Cormorant Garamond, Herr Von Muellerhoff and Allura (SIL Open Font License).

### Marvel

The Avengers "A" logo in the hero background, and the name *Avengers: Doomsday*, are trademarks and
copyrighted works of **Marvel** and **Marvel Studios** (part of The Walt Disney Company), credited
here as their owners: © MARVEL / © Marvel Studios. All rights belong to them.

This is a personal, non-commercial fan tribute, made only to show my own work. It is **not
affiliated with, endorsed by or sponsored by Marvel, Marvel Studios or Disney**. No ownership of
these marks or artwork is claimed. If you are a rights holder and want anything changed or removed,
please contact me through [Instagram](https://www.instagram.com/aiwithaarzoo/) and I'll take it down
straight away.

## License

The code is free to use, change and share. The photos, video and writing are mine, so please swap in
your own. The Marvel logo, artwork and names are **not** covered by this licence; they belong to
Marvel and Marvel Studios and must not be reused from this repo.
