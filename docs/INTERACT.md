# Interact in Gum and Studio

A top-level `Interact` turns parameters into a drawing. A handle lets the
author say how dragging a point changes those parameters. In Studio, open
**Params** and add [Pendulum](../gum-jsx-docs/docs/elements/code/Interact.jsx)
as a new page to try it.

```jsx
return (
  <Interact
    params={{
      length: { value: 2, min: 0.5, max: 3 },
      angle: { value: 30, min: -80, max: 80 },
    }}
    render={({ length, angle }) => {
      const a = angle * d2r
      const bob = [length * sin(a), -length * cos(a)]
      return (
        <Graph xlim={[-3.2, 3.2]} ylim={[-3.2, 0.4]} aspect={16 / 9}>
          <Line from={[0, 0]} to={bob} stroke-width={px(2)} />
          <Circle pos={[0, 0]} width={px(8)} fill={slate} />
          <Circle
            pos={bob} width={px(24)} fill={blue} stroke={none}
            handle={([x, y]) => ({
              length: hypot(x, y),
              angle: x || y ? atan2(x, -y) * r2d : angle,
            })}
          />
        </Graph>
      )
    }}
  />
)
```

## One drawing, many poses

Assign the JSX above to `const model = (...)`. Call `model.render(overrides)`
to get an ordinary Gum element. Returning `model` keeps it interactive in
Studio. Static exports use `model.render()` at the declared defaults.
Each parameter has a finite `value`. Set both `min` and `max` for a slider,
and optionally `step` for discrete values. Studio also provides number fields.

- **Video** can sample a parameter in time, e.g.
  `frame={({ time }) => model.render({ angle: 45 * sin(time) })}`.
  See [Bézier handles](../gum-jsx-docs/docs/gallery/text/bezier_handles.md).
- **Slides** can use an integer `page` parameter to show one step. In a
  Studio or CLI deck, an `Interact` contributes one page at its saved values.
  To export every step, put `{[1, 2, 3].map(page => model.render({ page }))}`
  inside a `Document`. Each call must return a `Page` or `Slide`. PDF can mix
  page sizes. PPTX requires a common size. See
  [The area of a circle](../gum-jsx-docs/docs/gallery/text/circle_area.md).

## Drag handles

Put a `handle` on a positioned element. The pendulum bob is the handle.
Its appearance comes from the same JSX that draws it in static output.
A dedicated control can use `interactive-only` to stay out of exports,
as in [panel dimensions](../gum-jsx-docs/docs/gallery/code/panel_dimensions.jsx).

- **Direct bindings** like `handle={["x", "y"]}` set two parameters.
  Try [network routing](../gum-jsx-docs/docs/gallery/code/network_drag.jsx).
- **Updaters** receive `([x, y], start)` and return a partial parameter
  update. The function and starting values belong to the pose at pointer
  down. Returning only `{ angle }` keeps the pendulum length constant.
- **Studio** uses the element's ink for the target. It adds the pointer
  displacement to the original anchor and calls `grip.unmap(point)` to recover
  the units of `pos`. Use numeric `Group` fractions as in the
  [space planner](../gum-jsx-docs/docs/gallery/code/space_planner.jsx),
  or fixed Cartesian `Graph` coordinates.

To build a host, create a `LayoutPass` with the resource
`{ interactive: { value: true, version: 1 } }` for preview layouts.
After layout, `model.grips(fragment)` gives each placement's point, bounds
and updater. Call `model.drag(grip, position, start)` to merge the update
with the starting values, snap to steps and clamp to bounds. Use an ordinary
layout pass for exports. Immutable elements and placements carry tokens
that reference the updaters without serializing functions.

Sliders and grips preview changes and update numeric `value` literals
together on release. Escape cancels. Dragging the bob to
`[0, -2]` changes only the angle to zero. Studio uses the editor's syntax
tree to locate each literal. A gesture affecting a computed or ambiguous input
stays entirely in preview, as does an edit that would break the saved drawing.
Use **Revert preview** to clear temporary changes. Exports use the saved
source and omit dedicated controls marked `interactive-only`.

## Further directions (speculative)

### What did I select? What should change?

A click selects one placement of an object, its **occurrence**. That one
selection can offer several edits.

| Level | Question | Examples |
| --- | --- | --- |
| Fragment | Where did the pointer land? | Hit testing through transforms and clips, snapping, selection outlines |
| Element | What can I do here? | Move a label, resize a box, drag a line endpoint |
| Program | Which input should change? | A data field, a shared parameter, a formula or a component definition |

One fragment can appear in several places. Conversely, one `Bars` fragment
can draw five bars. To select a single bar we may need its data key too.
Build on [Gum’s occurrence tracking](DOM.md#three-identities-with-different-jobs).
In editing mode, let Studio trace a hit through its placement, `source_key`,
component call and originating JSX expression.

### Loops and edit scope

In a 500 px wide `Group`, placing three windows at `[0.2, 0.5, 0.8]` or at
`origin + i * pitch` for `i = 0, 1, 2` produced identical SVG in Studio’s
runtime. Both start at `[100, 250, 400]` px. Drag the last window 20 px right.

| Scope | Source edit | Resulting centers (px) |
| --- | --- | --- |
| This window | Third entry `0.8 → 0.84` | 100, 250, 420 |
| Spacing | `pitch` from `0.3 → 0.32` | 100, 260, 420 |
| Whole row | `origin` from `0.2 → 0.24` | 120, 270, 420 |

Hover over a scope to preview every affected window. A modifier could cycle
scopes during a drag. For data, follow a stable record key across reordering.
For a generated row, offer to create an explicit exception before breaking
the pattern. Editing the shared `Window` definition could affect other rows too.

### Discovering degrees of freedom

Trace the selected property back to numeric literals and declared parameters.
Nudge each candidate, render again and measure **what else moves**. Increasing
`pitch` by `0.01` moves the windows by `[0, 5, 10]` px. Studio could use these
measurements to suggest scopes, then solve for the chosen inputs as in Apollo.
Check the result with a fresh render. If the target disappears or the mapping
is unstable, offer source navigation. Explicit handles take precedence.

[Handwired](https://github.com/chenglou/handwired) builds differentiable numeric
circuits in JavaScript. Its [gallery](https://github.com/chenglou/handwired/blob/main/src/learned-gallery/README.md)
uses gradients to fit photos to draggable rectangles. Could we differentiate
just the window position formula and compare its predictions with the measured
movements? Either approach could reveal what each input controls. The author
still chooses which relationships to preserve.
