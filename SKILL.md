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

## Page transitions

For a normal multi-page site, two lines give every link a smooth change. Put them on both pages:

```css
@media (prefers-reduced-motion: no-preference) { @view-transition { navigation: auto; } }
::view-transition-old(root), ::view-transition-new(root) { animation-duration: 220ms; }
```

To carry a photo from a list to its page, give both the same name. A name may appear only once per page, so set it on the tapped card or from the item's own ID:

```css
.project__photo { view-transition-name: var(--photo); } /* style="--photo: photo-42" on both pages */
```

- In a single-page app, wrap the route change in `document.startViewTransition`, or use the router's own option.
- Chrome, Edge and Safari support it between pages. Firefox supports it only within one page, so there the link simply works as before. That is fine: never delay a link to play an animation.
- Do not add a loading curtain. It makes a fast site slower.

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

Use the pointer to show something real: a preview of the project whose name is hovered, a "Drag" label over a slider, a lens on a detailed photo.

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
