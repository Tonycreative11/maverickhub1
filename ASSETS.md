# MAVERICK HUB — asset manifest

The site now runs on your footage. Everything is local: stills in `assets/img/`,
films and hover loops in `assets/video/`. No Vimeo, no third-party player.

Originals stay untouched in `../ALL ASSETS/`. This folder holds web versions only.

---

## 1. Films (26)

| File | Project | Format | Length |
| --- | --- | --- | --- |
| `assets/video/stake-poker.mp4` | Stake Poker — Film 01, the table | 9:16 | 01:00 |
| `assets/video/stake-poker-b.mp4` | Stake Poker — Film 02, the app | 9:16 | 00:54 |
| `assets/video/watchers.mp4` | Watchers | 2.35:1 (in a 16:9 frame) | 01:04 |
| `assets/video/hermanos-tacos.mp4` | Hermanos Tacos | 9:16 | 00:15 |
| `assets/video/main-ai.mp4` | Main AI | 16:9 | 01:11 |
| `assets/video/midea.mp4` | Midea | 16:9 | 00:30 |
| `assets/video/pandora.mp4` | Pandora | 9:16 | 00:18 |
| `assets/video/rhode.mp4` | Rhode | 9:16 | 00:15 |
| `assets/video/alo.mp4` | Alo | 9:16 | 00:11 |
| `assets/video/kayali.mp4` | Kayali | 9:16 | 00:25 |
| `assets/video/escato.mp4` | ESCATO | 9:16 | 00:15 |
| `assets/video/moni-blat.mp4` | Moni Blat | 16:9 | 00:10 |
| `assets/video/final-2.mp4` | Final 2 | 16:9 | 00:23 |
| `assets/video/privacy-film.mp4` | Privacy Film | 9:16 | 00:19 |
| `assets/video/name-in-lights.mp4` | Name in Lights | 9:16 | 00:10 |
| `assets/video/scentor-aura.mp4` | Scentor Aura | 9:16 | 02:00 |
| `assets/video/zalson.mp4` | Zalson | 9:16 | 00:18 |
| `assets/video/danube-properties.mp4` | Danube Properties | 9:16 | 00:20 |
| `assets/video/valentino.mp4` | Valentino | 9:16 | 00:16 |
| `assets/video/point-of-view.mp4` | Point of View | 9:16 | 00:11 |
| `assets/video/green-bag.mp4` | Green Bag | 9:16 | 00:12 |
| `assets/video/mone.mp4` | Mone | 9:16 | 00:11 |
| `assets/video/pusy.mp4` | Pusy | 9:16 | 00:14 |
| `assets/video/jessli.mp4` | Jessli | 9:16 | 00:21 |
| `assets/video/mosk.mp4` | MosK | 9:16 | 00:19 |
| `assets/video/woven.mp4` | Woven | 9:16 | 00:15 |
| `assets/video/bracelets.mp4` | Bracelets | 9:16 | 00:16 |

Every project page plays its own file with native controls — click to play, no autoplay,
no cookies. Vertical films are rendered in a 9:16 player so they are not cropped.

**To replace a film:** keep the filename, export H.264 MP4 at 720p or 1080p with AAC
audio and `+faststart`. Nothing else needs to change.

Encoding used here:

```bash
ffmpeg -i input.mp4 -vf "scale=-2:720" \
  -c:v libx264 -preset veryfast -crf 23 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart assets/video/<slug>.mp4
```

For a vertical film use `scale=720:-2` instead. `veryfast` at CRF 23 keeps a 720p
minute near 8–17 MB; `-preset slow` looks marginally better and takes a few times
longer — worth it only if you are re-encoding by hand.

## 2. Hover loops

`assets/video/<slug>-loop.mp4` — 5 seconds, silent, 960×540 (720 tall for vertical films),
CRF 28. These play on the Work index when a card is hovered, desktop only, and never
under reduced motion or Save-Data. If a loop is missing the card simply shows its still.

**Founder ambient loop:** `assets/video/studio-reveal-loop.mp4` — 20 seconds (10 s forward,
10 s reverse for a smooth loop), silent, 880×1100, no audio. It plays behind the
portrait on the home studio block and on About. The still (`portrait.jpg`) shows first,
then the video covers it. Under reduced motion the video is hidden and removed by
`site.js`.

**Founder films (About page):** eight silent tiles under `assets/video/f-*.mp4`,
with posters `assets/img/f-*.jpg`. They load and play only while on screen; under
reduced motion or with no JS the poster shows. Full cuts with sound stay in
`../ALL ASSETS/`.

| File | Source | Trim | Size |
| --- | --- | --- | --- |
| `f-four-looks.mp4` | `Tunmise_Four_Looks.mp4` | 0–10 s | 540×960 |
| `f-paper-flight.mp4` | `Kling_Paper_Flight.mp4` | 0–11 s | 544×960 |
| `f-hub-christmas.mp4` | `Maverick_Hub_Christmas.mp4` | full (5 s) | 540×960 |
| `f-christmas-card.mp4` | `Christmas_Card.mp4` | 10–17.5 s | 540×960 |
| `f-new-year-card.mp4` | `New_Year_Card.mp4` | 0.5–8 s | 540×960 |
| `f-garage-dreams.mp4` | `Garage_Dreams.mp4` | 16.5–24.5 s | 960×540 |
| `f-before-the-ramen.mp4` | `Before_the_Ramen.mp4` | 17–25 s | 960×540 |
| `f-magic-brush.mp4` | `Magic_Brush.mp4` | 3–11 s | 800×600 |

## 3. Stills

All are 2000 × 1125 JPEG except the vertical posters (`v-<slug>.jpg`, 9:16),
already graded. Framed on ink where the source is vertical
or scope — those are deliberately diptychs, not crops.

| File | Project | Source frame |
| --- | --- | --- |
| `p01.jpg` | Stake Poker | diptych: table from above, portrait |
| `p02.jpg` | Watchers | cockpit window, shot 5 |
| `p03.jpg` | Hermanos Tacos | taco dip, two frames |
| `p04.jpg` | Main AI | figure in the dark, 00:44 |
| `p05.jpg` | Midea | coffee machine |
| `p06.jpg` | Pandora | wrist and daylight |
| `p07.jpg` | Rhode | two looks |
| `p08.jpg` | Alo | street, two frames |
| `p09.jpg` | Kayali | red bottle, two frames |
| `p10.jpg` | ESCATO | can, two frames |
| `p11.jpg` | Moni Blat | bag on the back seat |
| `p12.jpg` | Final 2 | dog in the field |
| `p13.jpg` | Privacy Film | diptych: tinted panel, the presenter |
| `p14.jpg` | Name in Lights | diptych: ribbon on the box, the family by the tree |
| `p15.jpg` | Scentor Aura | diptych: the jar, the street hand-over |
| `p16.jpg` | Zalson | diptych: the alley chase, the pendant |
| `p17.jpg` | Danube Properties | diptych: the spill, the pavement |
| `p18.jpg` | Valentino | diptych: the jacket, the tie |
| `p19.jpg` | Point of View | diptych: the reach, the hand-off |
| `p20.jpg` | Green Bag | diptych: the bag on the seat, the carrier |
| `p21.jpg` | Mone | diptych: the stride, the bag on the pavement |
| `p22.jpg` | Pusy | diptych: the bottle on stone, the hand |
| `p23.jpg` | Jessli | diptych: the ear, the gift bag |
| `p24.jpg` | MosK | diptych: the bottle, the face |
| `p25.jpg` | Woven | diptych: the crane lift, the print |
| `p26.jpg` | Bracelets | diptych: the colonnade, the wrist |

Case-study stills: `s01`–`s03` Stake Poker (table, app, the read), `s04`–`s06` Watchers,
`s07`–`s09` Hermanos Tacos. `process.jpg` (1920 × 1080) is the pipeline band frame —
a figure over a cracked floor. `hero.jpg` (2400 × 1350) is the Watchers station frame.
`portrait.jpg` (1100 × 1375) is cropped from your studio portrait.

Replace any of these in place, same filename and ratio. Keep them under ~300 KB.

## 4. Descriptions and briefs

Each film's copy lives in `content/projects.json`:

- `brief` — the one-line ask, shown under the title on the project page
- `summary` — the index/lede sentence
- `card` — the line under the title on the Work index
- `sections` — the case-study body (label, head, paragraphs)
- `quote` — the pull quote (optional)
- `stills` — captions for the three supporting frames
- `credits` — the call sheet

All copy is written from the footage itself. Nothing claims a metric, an award or a
result. Edit the JSON and run `python3 tools/build.py`.

## 5. Still to fill in

| Field | Where |
| --- | --- |
| `[YOUR NAME]` | `content/site.json` → `founder`, plus every credit row |
| `[CITY]` | `content/site.json` → `city` |
| `maverickplushub@gmail.com` | `content/site.json` → `email` |
| Social URLs (`#`) | `content/site.json` → `social` |
| `url` (for canonical/OG) | `content/site.json` → `url` |
| `form_endpoint` | `content/site.json` → `form_endpoint` |

## 6. The concept label

Twenty-one films are brand studies made on spec (Midea, Pandora, Rhode, Alo, Kayali,
ESCATO, Moni Blat, Privacy Film, Name in Lights, Scentor Aura, Zalson, Danube
Properties, Valentino, Point of View, Green Bag, Mone, Pusy, Jessli, MosK, Woven,
Bracelets). The site labels them **Concept** and the copy says "not commissioned".
If any of those were paid work, change its `status` to `Client` and its `client` to the
brand name — the labels and the Work index counts update on rebuild.
