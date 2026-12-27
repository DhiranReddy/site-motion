---
name: site-motion
description: "Add page-level motion to a website: section and page transitions, parallax, scroll animation, cursor effects, media showcases. Use for 'make it feel like a $20,000 site' or 'the page feels flat'."
---

# Site motion

A cheap site and an expensive one often have the same sections. The difference is how one thing leads to the next. This skill covers movement across a whole page: between sections, between pages, on scroll, around the pointer, and in how photos are shown. Small control feedback (buttons, tabs, menus, toasts) belongs to a micro-interactions pass. Use the `premium-interactions` skill for it if it is available.

Motion does not rescue weak content. If the page has no real photos, no clear offer or no hierarchy, say so and fix that first.

## Workflow

1. **Look at the page moving.** Open it, scroll it on a phone and a desktop size, and click between pages. Note where it feels like a stack of unrelated blocks.
2. **Choose a budget.** One signature section transition, one page transition for the whole site, one quiet scroll behaviour, and at most one extra (parallax, cursor or showcase). All seven on one page is how a site starts to feel like a template demo.
3. **Tie it to the subject.** A freight company's service cards can stack like containers. A film studio's stills can open like a screen. If a move would suit any site, pick a quieter one.
4. **Build with CSS first.** Reuse the motion library already installed. Add one only when CSS cannot do the job.
5. **Test and report** as described at the end.

If the user asked for options, offer two or three with a reason each.

## The seven details

| Detail | Flat version | Better version | Skip it when |
|---|---|---|---|
| **Section transitions** | One block ends, the next begins | The next section arrives over, through or out of the last one | Dashboards, docs, checkout |
| **Page transitions** | White flash, then a new page | The old page leaves as the new one arrives, or a shared photo travels | Pages load slowly: fix that first |
| **Parallax** | Photo and text move as one | Background moves a little slower than the text | Text sits on the moving layer |
| **Scroll animation** | Everything is there on load, or everything fades up | A few things move because of where the reader is | Long reading pages |
| **Cursor interactions** | The pointer does nothing | The pointer previews, drags or reveals something | There is nothing real to reveal |
| **Media showcase** | A plain grid of images | Photos get a stage: a column that runs beside the text, a ring around a title, one that grows to full width | Fewer than four good photos |
| **Micro-interactions** | Controls change colour | Controls answer the tap | Never, but keep them quiet |

## Section transitions

Pick one and use it at the two or three places where the story really changes.

| Move | Looks like | Suits |
|---|---|---|
| **Stack** | The next card slides over, the last one shrinks slightly behind it | Services, steps, case studies |
| **Tilted sheet** | The next section comes up at a slight angle and straightens | Playful brands |
| **Curved edge** | The next section's top edge is an arc that flattens | Soft, warm brands |
| **Blocks** | Squares in brand colours fill in from the edge | Tech, games |
| **Colour change** | The background shifts to the next section's colour | Editorial. The cheapest one, and hard to get wrong |

Stack, with no script:

```css
.stack__item { position: sticky; top: 0; }
.stack__card { min-height: 100vh; min-height: 100svh; transform-origin: 50% 0; }

@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .stack { view-timeline: --stack block; }
    .stack__card { animation: recede linear both; animation-timeline: --stack; }
    /* one range per card: with n cards, card i recedes while card i + 1 arrives */
    .stack__card { animation-range: contain calc((var(--i) - 1) / (var(--n) - 1) * 100%) contain calc(var(--i) / (var(--n) - 1) * 100%); }
    .stack__item:last-child .stack__card { animation: none; }
  }
}
@keyframes recede { to { transform: scale(.92); filter: brightness(.8); } }
```

```html
<section class="stack" style="--n: 3">
  <div class="stack__item" style="--i: 1"><article class="stack__card">…</article></div>
  <div class="stack__item" style="--i: 2"><article class="stack__card">…</article></div>
  <div class="stack__item" style="--i: 3"><article class="stack__card">…</article></div>
</section>
```

**Only stack cards that fit the screen.** A sticky card taller than the screen hides its own ending, and nobody can scroll to it. Check at 320 px wide and on a phone held sideways, and turn the stack off there:

```css
@media (max-height: 560px) { .stack__item { position: static; } .stack__card { animation: none; min-height: 0; } }
```

No parent may have `overflow: hidden`, or sticky stops working. Use `overflow: clip`.

**Tabbing backwards can land on a covered card.** The browser thinks a link under another card is already in view, so it does not scroll. When a link on a covered card gets keyboard focus, scroll the page to where that card sat on top. Test with Shift+Tab from below the stack.

## Page transitions

For a normal multi-page site, two lines give every link a smooth change. Put them on both pages:

```css
@media (prefers-reduced-motion: no-preference) { @view-transition { navigation: auto; } }
::view-transition-old(root), ::view-transition-new(root) { animation-duration: 220ms; }
```

To carry a photo from a list to its page, give both the same name. A name may appear only once per page, so set it on the tapped card or from the item's own ID. A title can travel too, but only if both pages set it in the same font, weight and letter spacing. Otherwise it shows a ghost halfway:

```css
.project__photo { view-transition-name: var(--photo); } /* style="--photo: photo-42" on both pages */
```

- In a single-page app, wrap the route change in `document.startViewTransition`, or use the router's own option.
- Chrome, Edge and Safari support it between pages. Firefox supports it only within one page, so there the link simply works as before. That is fine: never delay a link to play an animation.
- **Colour cover:** one block in the brand colour sweeps over the old page and off the new one. It suits studios and portfolios. Keep the whole change under 500 ms, start loading the next page at once, and never hold a page that is ready.

## Parallax and scroll animation

```css
.scene { position: relative; overflow: clip; }
.scene__photo { position: absolute; inset: -12% 0; width: 100%; height: 124%; object-fit: cover; }

@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .scene { view-timeline: --scene block; }
    .scene__photo { animation: drift linear both; animation-timeline: --scene; }
    .grow { animation: grow linear both; animation-timeline: view(); animation-range: entry 20% cover 50%; }
  }
}
@keyframes drift { from { transform: translateY(-8%); } to { transform: translateY(8%); } }
@keyframes grow { from { clip-path: inset(12% 18% round 24px); } to { clip-path: inset(0 round 0); } }
```

- **Content is visible by default.** The hidden or shifted state lives only inside the `@supports` block. A page that waits for a script to show its text shows nothing when the script fails.
- **Small distances.** Parallax of 5 to 10% reads as depth. More looks like a fault, and makes some people feel sick.
- **Make the photo taller than its frame,** or the movement uncovers an empty strip.
- **Not everything fades up.** The same fade on every block is the most common sign of a generated page. Move the one thing that matters in each section.
- **Never take over the scroll.** No forced snapping between full screens, and no smooth-scroll library that changes how the wheel or trackpad feels, unless the user asks and accepts the cost.
- **Firefox does not support `animation-timeline` by default yet.** It gets the finished layout, still. Check current support before promising more.

## Cursor interactions

Two kinds are worth having:

- **Preview:** hovering a name in a list shows its photo, beside the pointer or in a fixed place on the right. Fade the other names slightly.
- **Lean:** large words, stickers or cut-outs shift a few pixels toward or away from the pointer, each by a different amount. Keep it under 12 px, and never on text people need to read.

Rules for both:

- Keep the normal cursor visible. Replacing it costs precision, and people who enlarge their pointer lose it.
- Only inside `@media (hover: hover) and (pointer: fine)`. On touch, show the preview in the page.
- Whatever hovering reveals must also appear on keyboard focus.
- Move the preview with `transform`, once per frame. Ease toward the pointer, and stop the loop when it has arrived.

```js
function followPointer(area, preview) {
  if (!matchMedia('(hover: hover) and (pointer: fine)').matches) return;
  const still = matchMedia('(prefers-reduced-motion: reduce)');
  let x = 0, y = 0, tx = 0, ty = 0, frame = 0;
  const step = () => {
    const ease = still.matches ? 1 : .18;
    x += (tx - x) * ease; y += (ty - y) * ease;
    preview.style.transform = `translate(${x}px, ${y}px)`;
    frame = Math.hypot(tx - x, ty - y) > .3 ? requestAnimationFrame(step) : 0;
  };
  area.addEventListener('pointermove', e => {
    const box = area.getBoundingClientRect();
    tx = e.clientX - box.left; ty = e.clientY - box.top;
    if (!frame) frame = requestAnimationFrame(step);
  });
}
```

## Ten effects by name

People often ask for one of these directly. Build the one that fits the subject, and do not collect them.

| Effect | What it does | Fits when | Main risk |
|---|---|---|---|
| **Parallax layers** | Cut-out objects at different depths pass in front of and behind the headline | You have two to four clean cut-outs | Objects covering the words |
| **Scroll video** | A clip plays forward and back with the scroll | The product changes: pours, opens, assembles | Heavy files, and jerky playback on phones |
| **Link preview** | Hovering a name shows its photo | Lists of places, projects or people | Touch users never see it |
| **Rising lines** | Headline lines come up one by one | One hero, once | Delays the most important text |
| **Hero zoom** | The page moves through an opening, such as a lens, window or door | The subject has a real opening | Blurry when enlarged |
| **Circle reveal** | A photo opens from a growing circle | One striking photo with a short line of text | Text unreadable halfway |
| **Film grain** | A faint moving texture over the page | Film, music, night, vintage | Drains batteries, muddies text |
| **Curved text** | Words follow a road, river or rim in the photo | The photo has a clear line to follow | Drifts off the line at other sizes |
| **Logo menu** | The mark opens into the menu, such as a paint fan | The logo is an object that opens | Nobody finds the menu |
| **Sticky titles** | Section names pile up at the top as you scroll | Three to five short sections, such as a food menu | Fills a small screen |

### One pinned stage for the big ones

Circle reveal, hero zoom and scroll video all need a scene that holds still while the reader scrolls. Where the browser lacks support, or with reduced motion, it is a normal one-screen section showing the finished picture.

```css
.pin__stage { position: relative; height: 100vh; height: 100svh; overflow: clip; }
.pin__layer { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }

@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .pin { height: 220vh; view-timeline: --pin block; }
    .pin__stage { position: sticky; top: 0; }
    .pin .circle, .pin .zoom { animation: circle-open linear both; animation-timeline: --pin; animation-range: contain 0% contain 85%; }
    .pin .zoom { animation-name: zoom-through; transform-origin: var(--hole, 50% 50%); }
  }
}
@keyframes circle-open { from { clip-path: circle(0%); } to { clip-path: circle(75%); } }
@keyframes zoom-through { 80% { opacity: 1; } to { transform: scale(9); opacity: 0; } }
```

- **Circle reveal.** Put the photo and a light copy of the headline together inside `.circle`, on top of the dark headline. The words then change colour exactly at the edge of the circle. Give the copy `aria-hidden="true"`.
- **Hero zoom.** The front image is a cut-out with a transparent hole, and the scene sits behind it. Set `--hole` to the centre of the hole, such as `38% 46%`. Without support the front image simply stays, so the page must make sense that way.
- **Length.** One extra screen of scrolling is enough. Long pinned scenes feel like a broken page.

### Scroll video

```js
function scrubVideo(pin, video) {
  if (matchMedia('(prefers-reduced-motion: reduce)').matches) { video.controls = true; return; }
  pin.style.height = '220vh';
  Object.assign(video.parentElement.style, { position: 'sticky', top: 0 });
  let queued = false;
  const seek = () => {
    queued = false;
    const box = pin.getBoundingClientRect();
    const progress = Math.min(1, Math.max(0, -box.top / (box.height - innerHeight)));
    if (video.duration && !video.seeking) video.currentTime = progress * (video.duration - .05);
  };
  const queue = () => { if (!queued) { queued = true; requestAnimationFrame(seek); } };
  addEventListener('scroll', queue, { passive: true });
  for (const type of ['loadedmetadata', 'seeked']) video.addEventListener(type, queue);
}
```

Use `<video muted playsinline preload="auto" poster="…">`, 3 to 6 seconds long. Normal files jump because they store few full frames, so encode with one every few frames: `ffmpeg -i in.mp4 -an -vf scale=1280:-2 -c:v libx264 -crf 25 -g 6 -movflags +faststart out.mp4`. The host must support range requests (most do, simple local servers do not), or the clip stays on its first frame. Aim under 3 MB, start loading it only when it is near, and test on a real phone. If it stutters there, use a set of still images drawn on a canvas.

### Rising lines, grain, titles and fan

```css
.line { display: block; overflow: clip; padding-block: .12em; margin-block: -.12em; }
.grain { position: fixed; inset: -100px; z-index: 50; pointer-events: none; opacity: .07;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='200' height='200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8' numOctaves='2' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='200' height='200' filter='url(%23n)'/%3E%3C/svg%3E"); }
.titles h2 { position: sticky; top: calc((var(--i) - 1) * 52px); min-height: 52px; margin: 0; z-index: 1; }
.fan { position: relative; width: 60px; height: 220px; }
.fan a { position: absolute; inset: 0; transform-origin: 50% calc(100% - 24px); visibility: hidden; }
.fan[data-open] a { visibility: visible; transform: rotate(calc((var(--i) - 1) * 18deg)); }

@media (prefers-reduced-motion: no-preference) {
  .line > span { display: block; animation: rise 600ms cubic-bezier(.2, .8, .2, 1) both; animation-delay: calc((var(--i) - 1) * 90ms); }
  .grain { animation: grain 600ms steps(1) infinite; }
  .fan a { transition: transform 260ms cubic-bezier(.2, .8, .2, 1), visibility 260ms; }
}
@keyframes rise { from { transform: translateY(110%); } }
@keyframes grain { 0% { transform: none; } 25% { transform: translate(-60px, 40px); } 50% { transform: translate(50px, -70px); } 75% { transform: translate(-30px, -50px); } }
@media (max-height: 560px) { .titles h2 { top: 0; } }
```

- **Rising lines.** Break the lines yourself, by meaning, and check them at 320 px. The last line should be in place within a second. Hero only, never on every heading.
- **Grain.** Keep it under about 8% and check text contrast with it on. Do not use `mix-blend-mode` over a whole page: it slows scrolling. Hide it on pages with long reading.
- **Sticky titles.** All the headings must share one parent, or each one leaves with its own section. Give anchors `scroll-margin-top` so the pile does not cover them.
- **Fan menu.** The logo becomes a real `<button>` with the word "Menu" near it, `aria-expanded`, and Escape to close. Keep it to five links with readable labels, and keep a normal link to the home page. On phones, use a plain list.

### Curved text

Draw the line in the same SVG as the photo, so both scale together and the words never leave the road:

```html
<h2 class="visually-hidden">Take the long way home</h2>
<svg viewBox="0 0 1600 900" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <image href="road.jpg" width="1600" height="900" />
  <path id="road" d="M100 200 C 500 100, 500 700, 900 600 S 1400 400, 1500 700" fill="none" />
  <text font-size="72" fill="#fff"><textPath href="#road">TAKE THE LONG WAY HOME</textPath></text>
</svg>
```

Trace the path over the real photo. Tight bends make letters collide, so keep curves wide or add letter spacing. On a tall phone screen the sides are cropped, so give it its own photo and path there.

## Media showcase

Do not just drop photos onto the page. Decide which one is the best, and give it the most room.

| Stage | How | Watch out for |
|---|---|---|
| **Side column** | Photos run past while the text beside them stays still | On phones, put each photo with its own text |
| **Ring** | Six to eight small photos around one title | They must not cover the title at any width |
| **Grow to full** | One photo widens to fill the screen as it arrives | Needs a large file. Serve sizes with `srcset` |
| **Drag row** | A sideways row that snaps | Native scrolling with `scroll-snap`, plus previous and next buttons |

Set width and height on every image so nothing jumps. Lazy-load what is below the first screen. Give any autoplaying video a pause button, no sound and a poster image. Use the client's own or licensed photos.

## Finish

Test at 320, 390, 768 and 1440 px, with reduced motion on, with the keyboard, with JavaScript off, and in a browser without scroll timelines. Scroll fast, backwards, and jump to an anchor in the middle. On a phone profile, check that the largest element still appears within 2.5 s and that scrolling does not stutter.

Report:

- **Chosen:** each move, where it is, and why it suits this site
- **Left out:** what was considered and rejected
- **Without support:** what people see in Firefox and with reduced motion
- **Not verified:** how it feels on a real phone, if it was not tried on one
