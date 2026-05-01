# Amiel Goco — Portfolio Site

Live at: **https://amielgoco.github.io**

---

## File Structure

```
amielgoco.github.io/
│
├── index.html              ← Main portfolio page (edit this)
├── assets/
│   ├── tweaks-panel.jsx    ← UI helper (don't edit)
│   ├── images/             ← All your portfolio images go here
│   │   ├── reach-hotel.jpg
│   │   ├── reach-chasm.png
│   │   ├── frenzies-arena-smg.png
│   │   ├── frenzies-arena-rifle.jpg
│   │   ├── frenzies-gun-rifle.png
│   │   ├── frenzies-gun-smg.png
│   │   ├── arkham-corridor.jpg
│   │   ├── detective-room.jpg
│   │   ├── detective-overhead.jpg
│   │   └── detective-desk.jpg
│   └── pdf/
│       └── resume.pdf      ← Drop your resume PDF here
│
└── README.md
```

---

## How to Update Your Portfolio

All content lives in the **CONFIG BLOCK** near the top of `index.html` — between the big comment banners. You never need to touch the layout code.

### 1. Update personal info
Find the `INFO` object (~line 80):
```js
const INFO = {
  name:       'Amiel Goco',
  email:      'amiel@example.com',    // ← your real email
  website:    'amielgoco.github.io',  // ← your GitHub Pages URL
  artstation: 'artstation.com/...',   // ← your ArtStation URL
  linkedin:   'linkedin.com/in/...',  // ← your LinkedIn URL
  resumePdf:  'assets/pdf/resume.pdf',// ← path to your PDF, or '' to hide button
};
```

### 2. Change the hero background image
Find the `HERO` object:
```js
const HERO = {
  bgImage: 'assets/images/reach-hotel.jpg', // ← swap to any image
};
```

### 3. Add a new environment piece
Find the `ENVIRONMENTS` array and add an object:
```js
{
  img:   'assets/images/your-new-image.jpg',
  title: 'Project Name',
  sub:   'Description · Engine',
  tag:   'PROJECT TAG',
  wide:  true,  // optional: spans 2 columns (use for hero shots)
},
```
Drop the image file in `assets/images/` first.

### 4. Add a new hard surface / weapon piece
Find the `HARD_SURFACE` array and add:
```js
{
  img:   'assets/images/your-weapon.jpg',
  title: 'Weapon Name',
  sub:   'Type · Software',
  tag:   'PROJECT TAG',
  tall:  true,  // optional: portrait aspect ratio (good for isolated renders)
  note:  'Updated renders coming', // optional: small disclaimer text on hover
},
```

### 5. Add your headshot
Find the `ABOUT` object:
```js
const ABOUT = {
  headshot: 'assets/images/headshot.jpg', // ← add your photo here
```
Drop `headshot.jpg` in `assets/images/`.

### 6. Update bio & stats
Still in the `ABOUT` object — edit the `bio` array (HTML is supported) and `stats` array.

### 7. Update the featured case study
Find the `FEATURED` object — edit `heroImg`, `meta`, `col1`, `col2`, and `breakdown` images.

---

## How to Deploy Updates

Using **GitHub Desktop** (easiest):
1. Edit files locally
2. Open GitHub Desktop → it shows changed files
3. Write a short commit message (e.g. "Add new Frenzies render")
4. Click **Commit to main** → **Push origin**
5. Live in ~60 seconds

Using **GitHub web** (no install):
1. Go to your repo on github.com
2. Click the file → pencil icon to edit, or drag new images into `assets/images/`
3. Click **Commit changes**

---

## Tweaks Panel (in-browser)

On the live site, click the **Tweaks** button in the toolbar to access:
- **Mood** — Void (dark) / Studio (blue-dark) / Editorial (warm-dark)
- **Accent hue** — slide between teal and emerald
- **Grid overlay** — toggle the hero background grid

---

## Adding a New Section / Page

To add a new full case study section:
1. Copy the `FeaturedProject` function in `index.html`
2. Rename it (e.g. `FrenzieCaseStudy`) and add a new config object like `FEATURED`
3. Add it to the `App` return JSX between `<FeaturedProject />` and `<Gallery />`
4. Add a nav link in the `Nav` function

To link to a separate HTML page (e.g. a full Frenzies case study):
1. Create `frenzies.html` in the root
2. Link to it: `<a href="frenzies.html">Frenzies</a>` in the nav

---

## Tips

- **Image format:** Use `.jpg` for photos/screenshots (smaller), `.png` for renders with transparency or crisp edges
- **Image size:** Aim for 1920px wide max, under 1MB each — compress with [Squoosh](https://squoosh.app) before uploading
- **NDA note:** Use the `note` field on gallery cards to flag "in-engine shots coming" without underselling
- **Resume PDF:** Keep it at `assets/pdf/resume.pdf` — update the file, the link stays the same
