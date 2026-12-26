# Design frames

`design/Tableside.fig` holds every screen. It is an OpenPencil document. UI follows the final frames, so read the frame before building or reviewing a screen.

## Frame ids

Code, decisions, specs and issues cite frames by their Pencil id (`jvB3q`). The `.fig` has its own ids (`1:33069`). `design/frame-ids.tsv` maps one to the other:

```sh
awk '$1 == "jvB3q" { print $2 }' design/frame-ids.tsv   # Pencil id -> .fig id
awk '$2 == "1:33069" { print $1 }' design/frame-ids.tsv # and back
```

Keep the existing citations. A frame made after the move has only a `.fig` id: cite that, and leave the table alone.

## Reading the file

- Use the `openpencil` CLI on the file (`openpencil --help`, and the `open-pencil` skill). It needs no running app. The `open-pencil` MCP server works on the document open in the desktop app.
- The file is large, so each command takes several seconds. Read one frame at a time.
- The file keeps hidden leftovers. Skip every subtree with `visible === false`.

```sh
F=design/Tableside.fig
openpencil node $F --id 1:33069                               # one node's properties
openpencil export $F --node 1:33069 -s 2 -o "$TMPDIR/f.png"   # a picture
openpencil export $F --node 1:33069 -f jsx -o "$TMPDIR/f.jsx" # structure and text
openpencil variables $F                                       # design tokens
openpencil find $F --name 'S1-04'                             # frames by name
```

Dump one frame's visible text and layout:

```sh
openpencil eval design/Tableside.fig --stdin <<'JS'
const out = [];
const walk = (n, depth) => {
  if (!n.visible || depth > 6) return;
  out.push('  '.repeat(depth) + [n.type, n.id, n.name, `${Math.round(n.x)},${Math.round(n.y)}`,
    `${Math.round(n.width)}x${Math.round(n.height)}`, n.type === 'TEXT' ? JSON.stringify(n.characters) : ''].join(' '));
  for (const c of n.children ?? []) walk(c, depth + 1);
};
walk(await figma.getNodeByIdAsync('1:33069'), 0);
console.log(out.join('\n'));
JS
```

## Finding a spec's frames

- Frame names carry the screen code (`S1-04`, `S5-10`, …). Each spec's screens sit in their own canvas band:

  | Spec | Canvas y |
  | --- | --- |
  | 1 | 3720–14774 (phone tables, More/Settings, S1-01–S1-12) |
  | 4 | 31000–45450 |
  | 5 | 46500–59137 (S5-10/S5-11 allowance lines at 52900 supersede S1-02 for those lines) |
  | 6 | 60500–74900 |
  | 7 | 76500–89300 |

  Use `openpencil find` for a spec not in the table.
- Build frames prefixed `[MVP]`; skip `[Later…]`, `superseded` and `retired` frames. A superseding frame names the frame it replaces.
- `Annotation — … (not UI)` frames under a screen are designer notes, in the pink `--annotation` color: read them, never draw them.
- The NOTES frame (`egBbr`, x 3700, y 5800) records design rulings per spec in columns, by question id (`Q3`, `S6-Q4`, …). Read the column for your spec.
- Phone frames are 390 wide; a frame without a fixed height scrolls.

## Editing

Edit only for a ticket that asks for frame changes.

- `.fig` is binary: git can't merge two edits. Work on one design branch at a time, and commit `design/Tableside.fig` alone on it.
- Edit in the OpenPencil app (by hand or through the MCP server), or headless with `openpencil eval design/Tableside.fig --stdin -w`. Don't do both at once: whichever saves last wins.
- Check each new or changed frame with `openpencil export`.
- Place new frames inside the spec's canvas band, clear of other frames. The NOTES board `egBbr` covers x 3700–6532, y 5800–9971.
- To give an instance's text a literal size where the component uses a `--text-*` variable, call `openpencil.unbindVariable(node, 'fontSize')` first. `setBoundVariable('fontSize', null)` is lost on save.
- Card suits (♠ ♣ ♥ ♦) use Noto Sans Symbols 2: Inter has no glyph for most of them.

### The move from Pencil

`Tableside.pen` was converted on 2026-12-26 with OpenPencil 0.19.0; its last version is in git at `f2dc4e8`. The converter dropped icon colour variables and some instance overrides (font size, stroke width, direction), and they were put back from the `.pen`. Fifteen instances whose direction differs from their component are now plain frames. Known differences: suits draw slightly smaller, and `[Later] 11 Multiplayer Table — Craps` is taller because its chat panel no longer clips.

## Copy

Frame copy is final, with one standing correction: the player-facing "Deviation log" is "Departures" (CONTEXT.md, *Strategy departure*). "Basic with deviations" stays: that is a playing deviation. A spec amendment can change other copy; later amendments win.

## Design tokens

The file's variables (`openpencil variables`; collections `mode`, with one mode, `dark`, and `text`, with `standard`, `large` and `larger`) are the source of truth; the Design System frame `bi8Au` (x 0, y −1249) draws them. `apps/mobile/src/theme/tokens.ts` mirrors the subset the app uses:

- `palette` keys are the camelCase of the variable name (`--muted-foreground` → `mutedForeground`). Add a variable when a screen needs it, with an `essentialPairs` entry for any text or graphic use.
- `--space-1..16` → `space`, `--radius-*` → `radius`, `--font-display` (Fraunces) / `--font-ui` (Inter) → `fonts`. Load each font weight a screen uses.
- `--vp-*` and `--navy-*` (video poker, later) and `--annotation` stay out of the app.
