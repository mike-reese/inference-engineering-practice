# Spine world

The Spine world draws the execution ladder as bands on one time axis, with a lens pane of the hardware or
architecture view at the cursor. Keys step between the stops of the focused tier, walk its rows, and fly up and
down the tiers. Band labels set the tier. The wheel zooms the axis; a double-click fits it. Space plays the events
inside the bounds.

## Sub-features

- `spine-step` ← → next stop, Shift ← → a stop one tier coarser, Alt ← → the next row of the tier's walk list (on this ladder, the same stops as ← →), ↑ ↓ fly.
- `spine-lens` `.sp2 .lhead button[data-mode=hw]` (also `split`, `arch`): one or two lens panes (`.sp2 .pane`).
- `spine-bands` `.sp2 .rl[data-band=i]`: a click sets execution tier i. Each label reads `<i+1> <tier><n> lane(s)`,
  plus ` · inferred` on R1's module band.
  When the lanes do not fit, the legend says `N lanes do not fit: wheel over the tier names, or shift + wheel, scrolls
  the bands`, and labels scrolled out of view are hidden.
- `spine-lanes` units open at the same time stack in lanes. `.sp2 .lhead button[data-lanes=request]` (`one per
  request`, the default) or `[data-lanes=packed]` (`reuse when free`); the choice persists in localStorage. The
  request band cuts each request into lifecycle states (request in, queued hatched, prefill, decode, stream out,
  missing rows dashed); a hover names the state, the rows it runs between and `lane i of n`.
- `spine-zoom` wheel on `#stage .spine svg` zooms the axis; a double-click fits it, and each of its clicks also
  selects or seeks.
- `spine-play` Space loops the bounds: time pace (the default) sweeps them, events pace visits each event; the bounds hold during play.

## How to get to it (user POV)

- "Show me" in the Rep world opens it. Otherwise click `Execution spine` in the header, or press W.

## Driving it with ccv

Preconditions:

- Baseline (README). Re-verified 2026-11-29 on `:7710` (`/mnt/ie-data/cc/store`), session `maint-b`.
- Open R1 at the measured request's send:
  `$CCV launch --size full --url "$(view '{"session":{"mode":"replay","rep":"I02A-L1","run":"'$R1'"},"world":"spine","focus":"execution","tiers":{"execution":2,"hardware":2,"architecture":4},"sel":{"eid":"client/sdk/measured/send#0"}}')"`,
  then `$CCV wait --expr 'typeof __cc.sel === "number"'`.

- **Open.** `sel` is `62124` (`client event: send`), `t` is `73378116661`, and `.ch-nav .pos` reads
  `execution › phase (3/6) · t = 73378.117 ms · 5456 stops here`.
- **Step.** `$CCV key ArrowRight` three times: `62126 client event: HTTP request built`, then
  `62127 client transport: connection.connect_tcp`, then `62129 network frame: SYN` (`t` `73379506723`).
- **Coarser stop.** `$CCV key ArrowRight --mods shift`: `62208 iteration: iteration 66` at `73381720350`; the tier
  stays phase.
- **Fly.** `$CCV key ArrowUp`: the position reads `execution › iteration (2/6) · … · 192 stops here`.
  `$CCV key ArrowDown` returns to phase.
- **Walk.** `$CCV key ArrowRight --mods alt`: `62209 component stamp: batch scheduled`, same `t`.
- **Lens.** `$CCV click --css '.sp2 .lhead button[data-mode=hw]'`: one pane, `hardware · 3 device`. `split`: two
  panes, `architecture` and `hardware · 3 device`. `arch`: one pane, `architecture`. Each `.ptitle`'s text ends with
  its zoom hint, `wheel zoom · drag pan`. Clicking the mode already on does nothing, and the mode persists in
  localStorage.
- **Band label.** At full size R1's 20 lanes overflow, so labels 4 to 6 are hidden and clicking them fails with
  `matched but not visible`. Scroll the bands as a user does: `$CCV wheel --css '.sp2 .rl[data-band="2"]' --dy 600
  --steps 3`. Then `$CCV click --css '.sp2 .rl[data-band="5"]'`: `__cc.tiers.execution` is `5` and the lit label is
  `6 kernel2 lanes`. Wheel back (`--dy -1200 --steps 4`) and click `data-band="2"`: `3 phase8 lanes`.
- **Lanes.** `$CCV click --css '.sp2 .lhead button[data-lanes=packed]'`: the request label reads `1 request1 lane`
  (3 lanes with `request`). Click `[data-lanes=request]` to restore it. `$CCV hover --css '#stage .spine svg' --frac
  0.5,0.35`, then read `.sp2 .spine svg title`: `request measured · prefill · 16.3 ms · from "new requests taken from
  the queue" (component stamp, row 62203) to "iteration 67" (iteration, row 63536) · lane 2 of 3`.
- **Zoom.** Read the axis with
  `$CCV eval '[...document.querySelectorAll(".sp2 .spine svg .axl")].map((t) => t.textContent).join(" ")'`: ticks
  2 µs apart (`73381.720 ms` to `73381.740 ms`). `$CCV wheel --css '#stage .spine svg' --dy -240 --steps 3`: ticks
  0.5 µs apart (`73381.7265 ms` to `73381.7335 ms`).
- **Fit.** `$CCV click --css '#stage .spine svg' --count 2`: the 2 µs ticks return. The clicks landed on no box,
  so they only sought: `sel` stays `62209` and `t` is fractional (`73381729922.6`).
- **Play.** `$CCV key " "`, wait 3 s, read `__cc`: `playing` true, `t` inside the bounds, the bounds equal to those
  at play start, `pace` `time`, `rate` `1`. `$CCV key " "` stops.
- **Console.** `$CCV console`: 0 errors.

## Gotchas

- Steps and walks add no history entries; only a selection by click or link does. A view opened at a selection
  starts with Back empty, so `[` does nothing there.
- A double-click is two clicks: each selects the row under it or seeks. Expect the selection to move.
- In time pace any bounds, long or short, play in 8 s at ×1 (2 s at ×4), looping.
- After any change to how the bands place units, run `devtools/verify/overlap_check.py` (about 2 s, half tile, the
  I02C code run): no two units open at the same time share y, and each stream (the boxes of one colour key, the
  8th field of each box) keeps its lanes. It reads `window.__spineLayout()` at the fitted view only; a page without
  that contract fails.
