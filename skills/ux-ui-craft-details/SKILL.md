---
name: ux-ui-craft-details
description: Use by default whenever building, polishing, or reviewing web or app UIs, interactive components, dashboards, menus, dropdowns, popovers, lists, tables, forms, OTP/code inputs, toasts, tabs, carousels, dialogs, toolbars, or motion and micro-interactions. Applies 25 UX/UI craft details (safe-triangle submenus, hold to delete, concentric corners, tabular and rolling numbers, origin-aware menus, shared-element expansion, blurred icon swaps, rubber-band scroll, staged modal focus, theme wipes, drag lift, avatar fan-out, toast stacks, swipe actions, checkmark draw, sliding tabs, staggered entrances, optimistic likes, error shake, instant tooltip groups) so interfaces feel responsive, legible, and intentional.
---

# UX/UI craft details

Follow the **25** details below, from @guanmo_ai's video "25 个细节，让你的 UX/UI更高级" ("25 details that make your UX/UI feel more premium"). Each one fixes a small moment where an interface feels broken, jumpy, ambiguous, or unresponsive.

Apply this skill automatically alongside `no-ai-design-slop`. That skill decides what the UI should **look** like (no slop tells, sound typography and color). This one decides how the UI should **behave** and how its small geometry and feedback details are built. Where both speak, both apply: `no-ai-design-slop` rule 19 bans decorative fade/stagger reveals on every section of a page, and detail 22 here is a short, one-time entrance for a view or component that is opening, not a scroll-reveal system.

## How to apply

- **Only where the pattern exists.** Apply a detail when the UI has that pattern (a submenu, a destructive action, a live counter, a toast stack). Never add unrelated gimmicks (decode effects, wipes, shakes) to static pages or content that has no such interaction.
- **Motion is feedback, not decoration.** Every animation here explains a change: where something came from, what changed, which way a number moved, that an action worked or failed.
- **Respect `prefers-reduced-motion: reduce`.** Keep the state change and the feedback, drop the movement: swap instantly or with a plain opacity fade, no shake, no roll, no wipe, no rubber-band stretch, no stagger. Use `@media (prefers-reduced-motion: reduce)` in CSS or the framework's reduced-motion hook.
- **Keep it fast.** Micro-interactions stay roughly 120–400ms with ease-out curves; only deliberate holds (detail 2) take longer. Animate `transform`, `opacity`, `filter`, and `clip-path`; avoid animating layout properties except where a detail says so (height collapse, FLIP).
- **Keyboard, touch, and screen readers still work.** Hover-only details need a focus or tap equivalent, and state changes are announced (`aria-live`, `role="status"`, `aria-invalid`) where they carry meaning.
- **Explicit user requests win** for a specific detail; still apply every other detail that fits.

**1. Safe triangle**
- Without it: Moving the cursor diagonally from a menu item (e.g. "Share") toward its submenu crosses a sibling item ("Rename"), which closes the submenu or opens another one. The video: "Why does this submenu keep closing?"
- Do: While a submenu is open, treat the triangle between the cursor's position when it left the parent item and the submenu's near edge (its top and bottom corners) as a safe zone. Track pointer movement; if the pointer is inside that triangle and heading toward the submenu, keep the submenu open and ignore hover on sibling items. Close or switch only when the pointer leaves the triangle, clearly moves away, or rests on another item (a short grace timeout of about 300ms also works as a fallback). Libraries such as Floating UI's `safePolygon` implement this.
- Use when: Menus with hover-opened submenus, nested dropdowns, or fly-out navigation on pointer devices. Not needed for click-opened menus.

**2. Hold to delete**
- Without it: One click on a destructive button deletes instantly ("One wrong click and your project is gone"), or a confirmation popup nags on every delete.
- Do: Require press-and-hold. A progress fill sweeps across the button over **2s** while held; releasing early drains the fill back in **0.2s** and nothing happens. Label it "Hold to delete". Support keyboard (hold Enter/Space) and provide an accessible alternative path where needed. Reduced motion: keep the hold timing, show progress without sweeping animation.
- Use when: Irreversible or costly destructive actions (delete project, wipe data). Keep Delete far from Save (`no-ai-design-slop` rule 25). Ordinary reversible deletes can use detail 20 plus undo instead.

**3. Concentric corners**
- Without it: A rounded element nested inside another rounded container has mismatched curves, so the gap looks fatter in the corners than along the straight edges. The video: "Why does this card look slightly off?"
- Do: `outer radius = inner radius + padding` (the video shows `88px = 48px + 40px`). Equivalently, `inner radius = outer radius − padding`, clamped at 0. Example: a card with a 24px radius and 8px padding holds an image with a 16px radius.
- Use when: Any nested rounded surfaces: cards with inner images, buttons inside padded containers, inputs inside panels, thumbnails in frames. Skip when the inner element touches the edge (no padding) or is not near a corner.

**4. Tabular numbers**
- Without it: Proportional digits have different widths (a "1" is narrower than an "8"), so live values and columns jitter horizontally as they update. The video: "Why is this number shaking?"
- Do: `font-variant-numeric: tabular-nums;` (or `font-feature-settings: "tnum" 1;`) so every digit gets the same width. One line of CSS.
- Use when: Live or updating numbers (prices, counters, timers, countdowns, stats), and numeric columns in tables and lists. Pairs with `no-ai-design-slop` rule 37 (right-align numeric columns).

**5. Origin-aware menus**
- Without it: A dropdown scales in from its own center, so it looks like it came out of nowhere. The video: "This menu comes out of nowhere."
- Do: Set `transform-origin` to the point nearest the trigger (e.g. `top right` for a menu opening below a right-aligned button) and animate `opacity 0 → 1` with `scale(0.95 → 1)`, optionally a few px of translate from the trigger, about 150–200ms ease-out. Radix, Floating UI, and Base UI expose the computed side/alignment (e.g. `--radix-dropdown-menu-content-transform-origin`) for this. Reduced motion: fade only.
- Use when: Dropdowns, popovers, selects, context menus, and menus opened from a button.

**6. Pulse to confirm**
- Without it: The user clicks an action (e.g. "Add to cart") and the result appears somewhere else on screen (the cart badge), so they are unsure it worked. The video: "Did that click do anything?"
- Do: When the state changes, give the target a subtle scale bump (about 1 → 1.15 → 1) plus an expanding ring pulse (a pseudo-element scaling out while fading, about 400–600ms). Reduced motion: brief highlight or color change instead.
- Use when: An action updates an indicator elsewhere: cart count, notification badge, saved/bookmark counters, inbox counts. This is feedback for a real change, not a decorative pulsing status dot.

**7. Expand the element**
- Without it: Clicking a card hard-cuts to a new detail page, and the user loses track of where they came from. The video: "A new page appears and you're lost."
- Do: Use a shared-element transition: the clicked card expands into the detail view, keeping its image and title continuous. Implement with the View Transitions API (`view-transition-name` on the shared elements, triggered on navigation or state change) or FLIP (measure first and last rects, invert with `transform`, play to identity), about 300–450ms ease-out. Reverse it on back. Keep URLs and back navigation working. Reduced motion: plain crossfade or instant navigation.
- Use when: Grid/list → detail flows: galleries, product cards, trip or project cards, media items.

**8. Blurred icon swap**
- Without it: An icon snaps to its new state (copy → check), which feels abrupt. The video: "The icon just snaps to a check."
- Do: Crossfade the two icons while both pass through a brief blur: outgoing icon `opacity 1 → 0`, `filter: blur(0) → blur(4px)`, slight `scale(1 → 0.8)`; incoming icon the reverse, optionally with a few degrees of rotation. About 150–250ms. Stack both icons in the same grid cell so layout does not shift. Reduced motion: plain crossfade or instant swap.
- Use when: Icon state toggles: copy/copied, play/pause, mute/unmute, expand/collapse, theme icons.

**9. Rubber band scroll**
- Without it: At the end of a list, further scrolling does nothing, so the user cannot tell whether they reached the end or the UI froze. The video: "Is this the end, or did it freeze?"
- Do: When scroll passes a boundary, translate the content past the edge with diminishing resistance, e.g. `offset = pull * 0.5 / (1 + pull / maxStretch)` capped around 40–80px, then spring it back (about 300–400ms) on release. Native overscroll on macOS/iOS already does this; for custom scroll areas, implement it on wheel/touch/drag. Optionally show a small "Top of list" / "End of list" hint. Do not break page scroll chaining unexpectedly (`overscroll-behavior` where appropriate). Reduced motion: no stretch; show the end hint instead.
- Use when: Custom scroll containers, horizontal carousels, drawers, and drag-scroll lists. Leave native page scrolling alone.

**10. Stage the focus**
- Without it: A dialog opens over an unchanged page, and attention is split. The video: "A dialog opens. Where do you look?"
- Do: Dim the backdrop (e.g. `rgba(0,0,0,0.4)`, optionally a light `backdrop-filter: blur()`) **and** subtly scale down the background app surface (about `scale(0.96)`, with rounded corners), over about 200–300ms, so the dialog is the clear focal point. Reverse on close. Trap focus, close on Escape, restore focus to the trigger. Reduced motion: dim only, no scaling.
- Use when: Modal dialogs, sheets, and confirmation prompts. Not for small popovers or tooltips.

**11. Dark mode wipe**
- Without it: Switching theme repaints the whole screen at once, which hits like a flash. The video: "Dark mode hits like a flash."
- Do: Reveal the new theme with a circular wipe expanding from the toggle button. With the View Transitions API: `document.startViewTransition(() => applyTheme())`, then animate `::view-transition-new(root)` with `clip-path: circle(0 at x y)` → `circle(r at x y)`, where `x, y` are the toggle's center and `r = Math.hypot(Math.max(x, innerWidth - x), Math.max(y, innerHeight - y))`, about 400–600ms. Fallback: an expanding circular clip on an overlay snapshot. Reduced motion or no support: switch instantly.
- Use when: A user-triggered light/dark toggle. Not for automatic theme changes on load.

**12. Rolling numbers**
- Without it: A KPI jumps from one value to another, and the viewer cannot tell whether it went up or down. The video: "The number changed. Up or down?"
- Do: Give each digit its own vertical slot (`overflow: hidden`, a column of 0–9). On change, roll changed digits up when the value increases and down when it decreases, about 300–600ms ease-out, with tabular numerals so widths stay fixed. Optionally show a small delta label ("Up 108", "Down 75"). Reduced motion: swap the number instantly.
- Use when: Dashboards, analytics, counters, and scores that update while visible. Not for static numbers or body text.

**13. Text decode**
- Without it: New status text simply appears, with no sense of transition. The video: "New text just appears."
- Do: Reveal the new text letter by letter: each character cycles through random glyphs briefly, then locks to the final character from left to right (about 20–40ms per character, total under about 1s). Keep the final text in the DOM for screen readers (e.g. visually hidden copy) and keep layout width stable (monospace or fixed width). Reduced motion: show the final text instantly.
- Use when: Occasional, prominent status transitions such as loading → "Access granted", verification results, or playful tech/terminal-style moments. Never on body text, and not on every label change.

**14. Drag lift**
- Without it: Dragging a row to reorder looks flat, and the drop position is unclear. The video: "Dragging a row feels flat."
- Do: On drag start, lift the dragged row: raise it with layered shadows, slight `scale(1.02)`, and a higher stacking order. Animate sibling rows apart with transforms to open a gap at the drop target (about 150–250ms ease-out), and settle the row into the gap on drop. Support keyboard reordering. Reduced motion: keep the lifted shadow and gap, skip scaling.
- Use when: Reorderable lists, kanban boards, sortable tables, drag-and-drop builders.

**15. Avatar fan-out**
- Without it: Overlapping avatar stacks hide faces, so it is hard to tell who is on a project. The video: "Who's actually in this project?"
- Do: On hover or focus-within, spread the avatars apart horizontally (animate margins or transforms from negative overlap to a small positive gap, about 200–300ms ease-out) and reveal each person's name under their avatar. Collapse back on leave. Provide the same reveal on tap/focus, and keep names available to screen readers regardless. Reduced motion: reveal names without the spreading motion.
- Use when: Overlapping avatar groups for members, collaborators, attendees.

**16. Toast stack**
- Without it: Several notifications pile up as separate boxes and bury the screen. The video: "Three alerts bury your screen."
- Do: Stack toasts into a compact deck: the newest in front, older ones behind, offset by about 8–12px and scaled down slightly (e.g. 0.95, 0.90) to show depth. On hover or focus, expand them vertically into a full list with gaps (about 200–300ms). Keep auto-dismiss timers paused while expanded or hovered, and announce toasts politely (`aria-live="polite"`). Reduced motion: no scaling animation; expand instantly.
- Use when: Apps that can show more than one toast at a time.

**17. Swipe actions**
- Without it: Archive/Delete buttons sit on every row and add clutter. The video: "Buttons on every row add clutter."
- Do: On touch, hide row actions behind the row and reveal them with a horizontal swipe (translate the row content, actions sit underneath on the trailing side). Snap open past a threshold (about 40–50% of the action width), close on swiping back or tapping elsewhere; a full swipe may trigger the primary action. Keep the same actions reachable by keyboard and on pointer devices (e.g. a hover/focus overflow menu or visible buttons on hover). Reduced motion: reveal without animation.
- Use when: Touch-first lists: mail, messages, notifications, task lists.

**18. Checkmark draw**
- Without it: A process finishes and the result just appears as plain text ("Payment done. That's it?").
- Do: Sequence it: spinner → the ring closes into a filled circle → the checkmark draws itself using SVG `stroke-dasharray` equal to the path length and `stroke-dashoffset` from the full length to 0, about 300–500ms ease-out. Announce completion to screen readers. Reduced motion: show the completed check without drawing.
- Use when: Completion of meaningful actions: payments, uploads, form submissions, task completion, verification.

**19. Carousel depth**
- Without it: Every carousel card looks the same, so the active one is unclear. The video: "Every card looks the same."
- Do: Make the active center card full size and fully opaque; scale adjacent cards down (about `scale(0.85–0.9)`) and dim them slightly (about `opacity 0.6–0.8`), transitioning as the active card changes (about 300ms). Keep inactive cards clickable to navigate, and expose the active slide (`aria-current` or similar). Reduced motion: keep the size/opacity difference, skip the transition.
- Use when: Center-focused carousels and cover-flow style galleries.

**20. Delete collapse**
- Without it: Removing a row makes the list jump as the rows below snap up. The video: "Delete a row and the list jumps."
- Do: Two phases: first fade the deleted row to `opacity: 0` (about 150ms), then collapse its height, padding, and margins to 0 (about 200–250ms ease-in-out) so the rows below glide up. Remove it from the DOM afterwards. Offer undo where the delete is reversible. Reduced motion: remove without animation, or fade only.
- Use when: Deleting, archiving, or dismissing items in lists, tables, and feeds.

**21. Sliding tabs**
- Without it: The active highlight jumps from one tab to another. The video: "The highlight blinks around."
- Do: Use one shared active pill that glides between tabs, interpolating both position and width. Implement with a shared layout animation (`layoutId` in Motion), FLIP, or by measuring the active tab's `offsetLeft`/`offsetWidth` and transitioning `transform: translateX()` and `width` (about 200–300ms ease-out). Keep proper tab semantics (`role="tablist"`, `aria-selected`). Reduced motion: move the pill instantly.
- Use when: Segmented controls, tab bars, filter chips with one active option.

**22. Staggered entrance**
- Without it: A view's content appears all at once as one flat block. The video: "Everything lands in one block."
- Do: When a view or component opens, bring in its related elements one by one in reading order (image, title, subtitle, CTA), each with a short fade plus small upward translate (about 8–12px), 200–350ms each, staggered by about **40–70ms**. Keep the whole sequence under about 600ms. Reduced motion: show everything at once or with one quick fade.
- Use when: A screen, card, panel, or onboarding step first appears. Not a scroll-triggered reveal on every section of a page (`no-ai-design-slop` rule 19).

**23. Optimistic like**
- Without it: The user taps Like and waits for the server before anything changes ("You tap, then wait for the server").
- Do: Update the UI immediately: filled heart, incremented count, small micro-celebration (a quick scale pop). Send the request in the background; show a quiet sync state if useful; on failure, roll back to the previous state and show a non-blocking error. Guard against double taps while a request is in flight.
- Use when: Low-risk toggles where success is the overwhelmingly likely outcome: likes, favorites, bookmarks, follows, read/unread, checklist ticks. Not for payments or destructive actions.

**24. Error shake**
- Without it: Invalid input fails quietly and the user does not notice ("Wrong code. Did you notice?").
- Do: On invalid submission, shake the field or OTP group horizontally (e.g. `translateX` keyframes 0, −8px, 8px, −6px, 6px, −3px, 0 over about 300–400ms), switch the border and error text to the error color, and show a short message ("Wrong code"). Set `aria-invalid="true"` and announce the error. Clear the error state when the user edits. Reduced motion: no shake; keep the red border and message.
- Use when: Failed validation on submit: wrong OTP/PIN, invalid login, rejected form fields.

**25. Instant tooltips**
- Without it: Every tooltip in a toolbar waits for its own hover delay, so scanning the toolbar is slow. The video: "Every tooltip makes you wait again."
- Do: Use a tooltip group: the first hovered button waits about 400–800ms before showing its tooltip; while the pointer moves to neighboring buttons in the same group, show their tooltips instantly (0ms delay). After the pointer leaves the group for a short grace period (about 300ms), reset to the initial delay. Show tooltips on keyboard focus too, and keep them accessible (`aria-describedby`).
- Use when: Toolbars and groups of icon buttons (formatting bars, editor tools, action rails).

## Pre-ship checklist

Before presenting a UI, component, or interaction, check each pattern that exists in the work:

- [ ] Hover submenus stay open while the pointer travels diagonally into them (safe triangle)
- [ ] Irreversible destructive actions use hold to confirm (2s fill, 0.2s drain) or an equivalent safeguard
- [ ] Nested rounded corners follow outer = inner + padding
- [ ] Live, updating, and columnar numbers use tabular numerals
- [ ] Dropdowns and popovers scale from their trigger (`transform-origin`)
- [ ] Actions that change an indicator elsewhere confirm it with a small pulse
- [ ] Cards that open details expand via a shared-element transition
- [ ] Icon state swaps blur/crossfade instead of snapping
- [ ] Custom scroll areas show resistance at their bounds
- [ ] Modals dim the backdrop and ease the background back
- [ ] Theme toggles wipe from the toggle button
- [ ] Changing counters roll in the direction of change
- [ ] Decode effects appear only on occasional status transitions
- [ ] Dragged rows lift and siblings open a gap
- [ ] Avatar stacks fan out on hover/focus to reveal names
- [ ] Multiple toasts stack into a deck and expand on hover
- [ ] Touch list rows hide actions behind swipe, with keyboard/pointer access
- [ ] Completion states draw the checkmark
- [ ] Carousels emphasize the active card with scale and opacity
- [ ] Deleted rows fade, then collapse, so the list glides
- [ ] Tab highlights slide and resize between tabs
- [ ] Opening views stagger related elements by 40–70ms, once, not on every scroll
- [ ] Likes and low-risk toggles update optimistically and roll back on error
- [ ] Invalid submissions shake and turn red, with an announced error
- [ ] Toolbar tooltips wait once, then show instantly across the group
- [ ] Every animation degrades gracefully under `prefers-reduced-motion`
- [ ] No detail was added where its pattern does not exist
