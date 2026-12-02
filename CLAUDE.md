# Design & motion rules (apply to everything I design)

Scope: slide decks, website pages, product UI, widgets, mockups, emails and any other visual output. Where a brand system exists (a global stylesheet, deck themes), keep its colours and type, and apply these rules to how the CSS and motion are written.

## Visual

- Nested rounded corners: inner radius = outer radius − padding.
- Borders: alpha colours (e.g. `rgb(0 0 0 / 0.12)`), not solid hex.
- Palettes: build in OKLCH, not HSL.
- Gradients: add `in oklch`, e.g. `linear-gradient(90deg in oklch, blue, orange)`.
- Icons: stroke width matches the weight of adjacent text.
- Carousels: fade edges with `mask: linear-gradient(90deg, transparent, black 15% 85%, transparent)`.
- Icon swaps: blur the outgoing icon as it fades out (`filter: blur(4px)`).
- Dark mode: show depth with lighter surfaces, not shadows.
- Full-height sections: `100dvh`, not `100vh`.

## Composition & colour (art direction)

Every rule here sits under the accessibility floor at the end. If a rule and a contrast ratio disagree, the ratio wins.

1. **Make the subject huge.** The person, product or hero figure is the largest thing on the page and may bleed past the frame (crop on one or two edges, never all four). It is the subject, not a thumbnail in a card. Crop so faces and the product's identifying shape stay whole. On mobile, scale it down until the headline still reads at full size and nothing scrolls sideways (`overflow-x: clip` on the section, not on `body` alone).
2. **Physical texture over flat digital fills.** Prefer paper, concrete, glass, fabric: a real photo surface, or a fine grain over the base colour. Avoid big solid blocks and decorative gradients as the main background (an existing brand gradient stays, used sparingly, `in oklch`). Texture is low amplitude: it may shift the background by at most 2% OKLCH lightness, so text contrast is checked against the darkest grain pixel on a light ground and the lightest on a dark one. Text never sits on a busy photo: give it a solid or frosted plate that meets the ratio. Under `prefers-contrast: more`, drop the texture.
3. **Three colours, chosen in this order.**
   - A pair: one neutral, one coloured. One is dark, one is light. They are the background and the type. Body text on its ground reaches 7:1 (AAA) where possible, 4.5:1 at minimum.
   - The accent: take the coloured one and turn at least 120° on the OKLCH hue wheel (shortest arc). Use it sparingly: on the subject, one highlighted word, or the one primary button. Never for body text, never on more than one element per screen or slide.
   - The accent needs two values when the page has light and dark surfaces: one that passes 4.5:1 on the light ground, one that passes 4.5:1 on the dark ground. As a fill, the label on it passes 4.5:1 too.
   - Greys, hairlines and status colours (success, warning, error) do not count as palette colours, but they meet the same ratios.

**Accessibility floor (always):** WCAG 2.2 AA. Text 4.5:1, large text (24px+, or 18.66px+ bold) and UI boundaries or icons 3:1. Colour is never the only signal (links underlined or weighted, states named). Visible focus ring at 3:1 against both the element and its ground. Every subject image has meaningful `alt`, decorative texture has `alt=""` or is CSS.

## Motion

- Entrances: `ease-out`. Moves: `ease-in-out`.
- Exits: about 20% shorter than the matching entrance.
- Dropdowns: 150–250ms.
- List rows: stagger by 30ms; stagger secondary details as they settle.
- Press: scale to 0.97.
- Moving knobs (toggles, sliders): stretch ~12% along the direction of travel.
- Object movement across space: follow an arc.
- Success: confirm with a pulse.
- Popovers: start at scale 0.95, enter from the trigger and exit back to it (`transform-origin` at the trigger).
- No bounce/overshoot on everyday UI.
- While held (drag, press-and-hold): no tween, track the pointer 1:1; animate on release.
- Overlap old and new states (crossfade), never a blank gap.
- Reveals and colour changes: mask/clip wipes rather than plain fades.
- Dragging past bounds: rubber-band, then settle back without overshoot.
- Shared elements across views: reuse the same `layoutId` (or `view-transition-name`) so the object morphs.
- Respect `prefers-reduced-motion`.
