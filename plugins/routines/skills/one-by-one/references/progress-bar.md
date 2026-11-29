# Progress bar (T3 Code)

Rendered with T3 Code's `html_render` at full chat width: a label and
`2 / 5 · 40%` above a thin rounded bar. The colours are T3 Code theme variables,
so the bar follows light and dark themes.

## Colours

| Name | Value |
| --- | --- |
| dark blue | `color-mix(in srgb,var(--info) 65%,#000)` |
| blue | `var(--info)` |
| light blue | `color-mix(in srgb,var(--info) 35%,var(--background))` |
| grey | `var(--border)` (the bar's background) |

## Single bar

Finished items dark blue, the current item blue, the rest grey. Item 3 of 10:

```html
<div style="font-size:12px"><div style="display:flex;justify-content:space-between;color:var(--muted-foreground);margin-bottom:4px"><span>TOPIC · DECISIONS</span><span>3 / 10 · 30%</span></div><div style="height:8px;border-radius:999px;background:var(--border);overflow:hidden;display:flex"><i style="width:20%;background:color-mix(in srgb,var(--info) 65%,#000)"></i><i style="width:10%;background:var(--info)"></i></div></div>
```

## Two levels

For a step that has chunks of its own, add a second bar under the first; never
more than two levels. The top bar shows finished steps dark blue, then the
current step's segment split into its chunks so far (including the current one)
blue and its chunks ahead light blue, then the remaining steps grey. The second
bar is that segment enlarged: blue up to and including the current chunk, light
blue after it.

Step 4 of 7 with chunk 3 of 5 (widths: dark 3/7, blue 3/5 of 1/7, light 2/5 of 1/7):

```html
<div style="font-size:12px;display:flex;flex-direction:column;gap:8px">
<div><div style="display:flex;justify-content:space-between;color:var(--muted-foreground);margin-bottom:4px"><span>OUTER LABEL</span><span>4 / 7 · 57%</span></div><div style="height:8px;border-radius:999px;background:var(--border);overflow:hidden;display:flex"><i style="width:42.86%;background:color-mix(in srgb,var(--info) 65%,#000)"></i><i style="width:8.57%;background:var(--info)"></i><i style="width:5.71%;background:color-mix(in srgb,var(--info) 35%,var(--background))"></i></div></div>
<div><div style="display:flex;justify-content:space-between;color:var(--muted-foreground);margin-bottom:4px"><span>INNER LABEL</span><span>3 / 5 · 60%</span></div><div style="height:8px;border-radius:999px;background:var(--border);overflow:hidden;display:flex"><i style="width:60%;background:var(--info)"></i><i style="width:40%;background:color-mix(in srgb,var(--info) 35%,var(--background))"></i></div></div>
</div>
```

Pass a height of about 80 px to `html_render` for one bar and 110 px for two.
